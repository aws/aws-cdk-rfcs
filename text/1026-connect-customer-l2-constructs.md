# Amazon Connect Customer L2 Constructs

* **Original Author(s):**: @jbeale
* **Tracking Issue**: #1026
* **API Bar Raiser**: @TBD

Connect Customer has 39 CloudFormation resource types and no L2 constructs. Customers build contact
centres from L1s: instance-scoped IAM ARNs assembled by hand, raw property bags with no defaults or
validation, and no typed path between an instance and the resources that hang off it. This RFC
proposes `@aws-cdk/aws-connect-alpha`, L2 constructs for the `AWS::Connect` namespace, covering the
37 resource types that have a generated L1 today.

**On the name.** Amazon Connect Customer is the current name for the product previously called Amazon
Connect; "Amazon Connect" now refers to a set of agentic AI solutions for different business
functions, of which Connect Customer is the contact centre one. The CloudFormation namespace is
unchanged and is still `AWS::Connect`, so the module is `aws-connect-alpha`: CDK module names follow
the CloudFormation namespace rather than the product name, which is what keeps them stable across
rebranding. This RFC uses "Connect Customer" for the product and `AWS::Connect` for the namespace, and
they are not expected to converge.

Three sibling modules are proposed separately, so that each can be reviewed and released on its own:
Connect Customer Cases, Customer Profiles, and the `AWS::Wisdom` namespace behind AI agents for
real-time assistance, the feature previously branded Amazon Q in Connect. Contact flow *content* is
[RFC 1022](https://github.com/aws/aws-cdk-rfcs/pull/1025), already under review.

## Working Backwards

### README

```ts
import * as connect from '@aws-cdk/aws-connect-alpha';
```

During the alpha the L1s stay at `aws-cdk-lib/aws-connect`; the L2s are a separate package. Both can
be used in the same stack.

#### An instance and the resources on it

```ts
const instance = new connect.Instance(this, 'ContactCenter', {
  identityManagement: connect.IdentityManagementType.SAML,
  instanceAlias: 'acme-support',
  contactLens: true,
  contactFlowLogs: true,
});
```

`inboundCalls` and `outboundCalls` default to `true`. The other eleven entries of the required
`Attributes` property are named, optional props rather than a map, so each carries its own type and
documentation.

```ts
const businessHours = new connect.HoursOfOperation(this, 'BusinessHours', {
  instance,
  hoursOfOperationName: 'Business Hours',
  timeZone: 'America/New_York',
  config: [{
    day: connect.Day.MONDAY,
    startTime: connect.TimeOfDay.of(8, 0),
    endTime: connect.TimeOfDay.of(18, 0),
  }],
});

const supportQueue = new connect.Queue(this, 'SupportQueue', {
  instance,
  queueName: 'General Support',
  hoursOfOperation: businessHours,
  maxContacts: 10,
});

const routingProfile = new connect.RoutingProfile(this, 'SupportRouting', {
  instance,
  routingProfileName: 'Support Agents',
  defaultOutboundQueue: supportQueue,
  mediaConcurrencies: [
    { channel: connect.Channel.VOICE, concurrency: 1 },
    { channel: connect.Channel.CHAT, concurrency: 3 },
  ],
});
```

The queues a routing profile draws from are added with a mixin rather than a constructor prop,
because the collection is additive — see [Mixins](#mixins).

#### Contact flows

`ContactFlow` and `ContactFlowModule` live here, and take their flow-language document as a string.
[RFC 1022](https://github.com/aws/aws-cdk-rfcs/pull/1025) builds that document from typed action
constructs and defers the resource L2s to this module, so the two compose:

```ts
import * as connectflows from '@aws-cdk/aws-connect-flow-builder-alpha';

declare const greeting: connectflows.NonTerminalAction;

const mainFlow = new connect.ContactFlow(this, 'MainFlow', {
  instance,
  contactFlowName: 'Main Inbound Flow',
  type: connect.ContactFlowType.CONTACT_FLOW,
  content: connectflows.FlowContent.forFlow(greeting).render(this),
});
```

A flow you already hold as JSON needs no builder:

```ts
const imported = new connect.ContactFlow(this, 'ImportedFlow', {
  instance,
  contactFlowName: 'Exported From Designer',
  type: connect.ContactFlowType.CONTACT_FLOW,
  content: readFileSync('./flows/main-inbound.json', 'utf-8'),
});
```

#### Phone numbers, users and security

```ts
const phoneNumber = new connect.PhoneNumber(this, 'MainLine', {
  instance,
  type: connect.PhoneNumberType.TOLL_FREE,
  countryCode: 'US',
  contactFlow: mainFlow,
});

const agentProfile = new connect.SecurityProfile(this, 'AgentSecurity', {
  instance,
  securityProfileName: 'Support Agent',
});

new connect.User(this, 'Agent', {
  instance,
  username: 'jdoe',
  routingProfile,
  securityProfiles: [agentProfile],
  phoneConfig: { phoneType: connect.PhoneType.SOFT_PHONE, autoAccept: true },
});
```

A security profile's permissions are added with the `SecurityProfilePermissions` mixin rather than a
constructor prop, because the collection is additive — see [Mixins](#mixins).

`Permission`, `Channel` and `IntegrationType` are enum-like classes rather than enums, so an
unrecognized value does not need a CDK release *[awslint:no-unrecognized-enums]*:

```ts
connect.Permission.of('Queues.View');
```

`Permission` is the one that makes this load-bearing. Connect Customer documents **264** security
profile permissions: two bare strings, `BasicAgentAccess` and `OutboundCallAccess`, plus 262 of the
form `Resource.Action` over 104 resources and 39 actions — `Queues.View`, `HoursOfOperation.Edit`,
`AccessMetrics.RealTimeMetrics`, `QConnectAIAgents.Create`. How to express that set is open issue 9.

#### Associating other services with the instance

`AWS::Connect::IntegrationAssociation` is how Cases, Wisdom assistants, Lex bots, Lambda functions and
data lakes attach to an instance. It is an `AWS::Connect` resource, so it lives here:

```ts
declare const casesDomainArn: string;

instance.addIntegration('Cases', {
  integrationType: connect.IntegrationType.CASES_DOMAIN,
  integrationArn: casesDomainArn,
});
```

The association takes the target's ARN as a string rather than a typed construct reference. That is
deliberate: it keeps this module unaware of the sibling modules, so none of them has to be released
or reviewed before this one. A typed layer is open issue 4.

Cases is the clearest case for the L2. The `AWS::Cases::Domain` documentation states that creating a
domain "will not associate your Connect instance to Cases domain. Instead, use the Connect
`CreateIntegrationAssociation` API" — CloudFormation offers no declarative path from the Cases side at
all. This construct is that path.

#### Grants

```ts
declare const processor: lambda.IFunction;

supportQueue.grants.read(processor);
instance.grants.startOutboundContact(processor);
instance.grants.manageContactAttributes(processor);
```

Grants are Facade classes exposed as a readonly property rather than methods on the resource
interface *[awslint:no-grants]*, which is what lets the same grant work against an L1 `CfnInstance`
as against the L2. Each method names a customer intent, not a wildcard: there is no `grants.all()`.

#### Metrics

```ts
const queueSize = supportQueue.metrics.contactsInQueue();

new cloudwatch.Alarm(this, 'QueueBacklogAlarm', {
  metric: queueSize,
  threshold: 20,
  evaluationPeriods: 3,
});
```

#### Importing existing resources

```ts
const existingInstance = connect.Instance.fromInstanceArn(
  this, 'Existing', 'arn:aws:connect:us-east-1:123456789012:instance/abc-123',
);

const existingQueue = connect.Queue.fromQueueArn(
  this, 'ExistingQueue',
  'arn:aws:connect:us-east-1:123456789012:instance/abc-123/queue/def-456',
);

existingQueue.grants.read(processor);
```

## Mixins

Connect Customer provides mixins that can be applied to L1 and L2 constructs to add optional
functionality. A mixin is applied with `.with()`, composes with other mixins, and can be applied more
than once.

Every mixin in this module exists for the same reason: it owns an **additive** collection.
`CfnPropsMixin` sets L1 properties through `combine()`, and `MIXINS_DESIGN_GUIDELINES.md` states that
`combine()` **overrides** arrays rather than merging them. Appending to a collection therefore needs a
custom `applyTo()`, which is a hand-written mixin. Each one below appends to the collection it owns;
none replaces it.

The L1 examples below use the generated constructs, which stay in `aws-cdk-lib` during the alpha:

```ts
import * as connectlib from 'aws-cdk-lib/aws-connect';
```

### QueueQuickConnects

The quick connects an agent can transfer to from this queue.

```ts
declare const transferToSales: connect.IQuickConnect;

// Applied to L1:
new connectlib.CfnQueue(this, 'L1Queue', {
  instanceArn: instance.instanceArn,
  name: 'General Support',
  hoursOfOperationArn: businessHours.hoursOfOperationArn,
}).with(new connect.mixins.QueueQuickConnects([transferToSales]));

// Applied to L2:
new connect.Queue(this, 'Queue', {
  instance,
  queueName: 'General Support',
  hoursOfOperation: businessHours,
}).with(new connect.mixins.QueueQuickConnects([transferToSales]));
```

### QueueAdditionalEmailAddresses

Email addresses the queue can send and receive on, beyond the one in its outbound email
configuration.

```ts
declare const supportInbox: connect.IEmailAddress;

// Applied to L1:
new connectlib.CfnQueue(this, 'L1Queue', { /* required props */ })
  .with(new connect.mixins.QueueAdditionalEmailAddresses([supportInbox]));

// Applied to L2:
new connect.Queue(this, 'Queue', { /* ... */ })
  .with(new connect.mixins.QueueAdditionalEmailAddresses([supportInbox]));
```

### RoutingProfileQueues

The queues a routing profile draws contacts from, with the channel each entry serves and its routing
order. The collection is additive by service design: the Connect Customer console instructs you to
"add the queue twice" to give one queue different priorities on different channels, so duplicates are
intentional and nothing is de-duplicated on merge.

```ts
// Applied to L1:
new connectlib.CfnRoutingProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.RoutingProfileQueues([{
    queue: supportQueue,
    channel: connect.Channel.VOICE,
    priority: 1,
    delay: Duration.seconds(0),
  }]));

// Applied to L2:
new connect.RoutingProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.RoutingProfileQueues([{
    queue: supportQueue,
    channel: connect.Channel.VOICE,
    priority: 1,
    delay: Duration.seconds(0),
  }]));
```

### RoutingProfileManualAssignmentQueues

Queues whose contacts an agent picks up manually rather than being routed to. Tasks, emails and chats
only; `Channel.VOICE` is rejected at construction.

```ts
// Applied to L1:
new connectlib.CfnRoutingProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.RoutingProfileManualAssignmentQueues([{
    queue: supportQueue,
    channel: connect.Channel.TASK,
  }]));

// Applied to L2:
new connect.RoutingProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.RoutingProfileManualAssignmentQueues([{
    queue: supportQueue,
    channel: connect.Channel.TASK,
  }]));
```

### SecurityProfilePermissions

The permissions the profile grants.

```ts
// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', {
  instanceArn: instance.instanceArn,
  securityProfileName: 'Support Agent',
}).with(new connect.mixins.SecurityProfilePermissions([
  connect.Permission.BASIC_AGENT_ACCESS,
  connect.Permission.QUEUES_VIEW,
  connect.Permission.ACCESS_METRICS_REAL_TIME_METRICS,
]));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', {
  instance,
  securityProfileName: 'Support Agent',
}).with(new connect.mixins.SecurityProfilePermissions([
  connect.Permission.BASIC_AGENT_ACCESS,
  connect.Permission.QUEUES_VIEW,
  connect.Permission.ACCESS_METRICS_REAL_TIME_METRICS,
]));
```

### SecurityProfileApplications

Third-party applications and MCP servers the profile gives agents access to.

```ts
// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileApplications([{
    namespace: 'my-crm',
    permissions: ['ACCESS'],
  }]));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileApplications([{
    namespace: 'my-crm',
    permissions: ['ACCESS'],
  }]));
```

### SecurityProfileAllowedFlowModules

The flow modules linked to the profile.

```ts
declare const callbackModuleId: string;

// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileAllowedFlowModules([
    { flowModuleId: callbackModuleId },
  ]));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileAllowedFlowModules([
    { flowModuleId: callbackModuleId },
  ]));
```

### SecurityProfileAccessControl

Restricts which resources the profile can reach, by resource tag or by agent hierarchy.

```ts
// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileAccessControl({
    allowedAccessControlTags: { Department: 'Support' },
    tagRestrictedResources: ['Queue'],
  }));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileAccessControl({
    allowedAccessControlTags: { Department: 'Support' },
    tagRestrictedResources: ['Queue'],
  }));
```

This mixin owns three L1 properties, rather than one each, because tag-based and hierarchy-based
access control is one concept in the service documentation — see the Internal FAQ.

### UserProficiencies

A user's skill levels against the instance's predefined attributes, used by routing.

```ts
// Applied to L1:
new connectlib.CfnUser(this, 'L1User', { /* required props */ })
  .with(new connect.mixins.UserProficiencies([
    { attributeName: 'Language', attributeValue: 'English', level: 5 },
  ]));

// Applied to L2:
new connect.User(this, 'Agent', { /* ... */ })
  .with(new connect.mixins.UserProficiencies([
    { attributeName: 'Language', attributeValue: 'English', level: 5 },
  ]));
```

### HoursOfOperationHierarchy

Links an hours of operation to parents and children.

```ts
declare const regionalHours: connect.IHoursOfOperation;

// Applied to L1:
new connectlib.CfnHoursOfOperation(this, 'L1Hours', { /* required props */ })
  .with(new connect.mixins.HoursOfOperationHierarchy({ parents: [regionalHours] }));

// Applied to L2:
new connect.HoursOfOperation(this, 'Hours', { /* ... */ })
  .with(new connect.mixins.HoursOfOperationHierarchy({ parents: [regionalHours] }));
```

Like `SecurityProfileAccessControl`, this owns two L1 properties — parents and children — because a
hierarchy link is one concept.

### HoursOfOperationOverrides

Replaces the normal hours for a date range, such as a public holiday.

```ts
// Applied to L1:
new connectlib.CfnHoursOfOperation(this, 'L1Hours', { /* required props */ })
  .with(new connect.mixins.HoursOfOperationOverrides([{
    overrideName: 'ThanksgivingClosure',
    effectiveFrom: '2027-11-25',
    effectiveTill: '2027-11-26',
    config: [{
      day: connect.Day.THURSDAY,
      startTime: connect.TimeOfDay.of(0, 0),
      endTime: connect.TimeOfDay.of(0, 0),
    }],
  }]));

// Applied to L2:
new connect.HoursOfOperation(this, 'Hours', { /* ... */ })
  .with(new connect.mixins.HoursOfOperationOverrides([{ /* as above */ }]));
```

### WorkspaceAssociations

The resources an agent workspace surfaces.

```ts
// Applied to L1:
new connectlib.CfnWorkspace(this, 'L1Workspace', { /* required props */ })
  .with(new connect.mixins.WorkspaceAssociations([mainFlow.contactFlowArn]));

// Applied to L2:
new connect.Workspace(this, 'Workspace', { /* ... */ })
  .with(new connect.mixins.WorkspaceAssociations([mainFlow.contactFlowArn]));
```

### EmailAddressAliases

Additional addresses that deliver to one email address resource.

```ts
declare const helpAlias: connect.IEmailAddress;

// Applied to L1:
new connectlib.CfnEmailAddress(this, 'L1Email', { /* required props */ })
  .with(new connect.mixins.EmailAddressAliases([helpAlias]));

// Applied to L2:
new connect.EmailAddress(this, 'Email', { /* ... */ })
  .with(new connect.mixins.EmailAddressAliases([helpAlias]));
```

### NotificationRecipients

Who a notification goes to.

```ts
// Applied to L1:
new connectlib.CfnNotification(this, 'L1Notification', { /* required props */ })
  .with(new connect.mixins.NotificationRecipients(['supervisor@example.com']));

// Applied to L2:
new connect.Notification(this, 'Notification', { /* ... */ })
  .with(new connect.mixins.NotificationRecipients(['supervisor@example.com']));
```

### PredefinedAttributePurposes

Categories that let a predefined attribute appear in specific admin-website UI elements.

```ts
declare const purpose: string;

// Applied to L1:
new connectlib.CfnPredefinedAttribute(this, 'L1Attribute', { /* required props */ })
  .with(new connect.mixins.PredefinedAttributePurposes([purpose]));

// Applied to L2:
new connect.PredefinedAttribute(this, 'Attribute', { /* ... */ })
  .with(new connect.mixins.PredefinedAttributePurposes([purpose]));
```

`purposes` stays `string[]` rather than becoming an enum-like class: `CreatePredefinedAttribute`
documents `Purposes` as `[ "string" ]` and publishes no value set, so there is nothing to enumerate.

### Using L1 Property Mixins

For L1 properties not covered by the L2 construct or hand-written mixins, use the auto-generated
property mixins from `@aws-cdk/cfn-property-mixins`:

```ts
import { CfnQueuePropsMixin } from '@aws-cdk/cfn-property-mixins/aws-connect';

new connect.Queue(this, 'Queue', { /* ... */ })
  .with(new CfnQueuePropsMixin({
    outboundCallerConfig: { outboundCallerIdName: 'Acme Support' },
  }));
```

This is the escape hatch for a service property that lands between CDK releases. It is unrelated to
the feature decomposition in the Internal FAQ, and because `combine()` overrides arrays, it cannot be
used to append to any collection a hand-written mixin above owns.

---

Ticking the box below indicates that the public API of this RFC has been signed-off by the API bar
raiser (the `status/api-approved` label was applied to the RFC pull request):

```
[ ] Signed-off by API Bar Raiser @xxxxx
```

## Public FAQ

### What are we launching today?

`@aws-cdk/aws-connect-alpha`, an experimental module with L2 constructs for the `AWS::Connect`
namespace: `Instance`, `Queue`, `RoutingProfile`, `ContactFlow` and `ContactFlowModule`,
`PhoneNumber`, `HoursOfOperation`, `User`, `SecurityProfile`, `QuickConnect`, `Rule`,
`IntegrationAssociation`, the `DataTable` family, `Workspace` and the rest — 37 constructs, one for
each resource type with a generated L1 — plus 15 mixins and grants and metrics Facades. It adds no
CloudFormation resource types and changes no existing module.

### Why should I use this feature?

- **IAM that is correct by construction.** Connect Customer authorizes against instance-scoped ARNs
  that nest resource ids inside the instance ARN. Hand-written policies get this wrong quietly.
  `grants` builds them from the resource.
- **The associations CloudFormation does not model.** Attaching Cases to an instance has no
  declarative CloudFormation path; `IntegrationAssociation` with a typed `IntegrationType` is one.
- **Typed references instead of ARN strings.** A queue's hours of operation, a phone number's flow, a
  user's routing profile are all construct references, so a rename or deletion is a compile error
  rather than a deploy failure.
- **Collections you can add to.** A routing profile's queues, a security profile's permissions and a
  user's proficiencies are mixins that append, so a second stack or a second construct file can
  extend one that already exists instead of restating the whole list.
- **Metrics without ARN assembly.** `queue.metrics.contactsInQueue()` instead of constructing
  dimensions by hand.

### Who is the target customer?

Any AWS customer deploying Connect Customer through the CDK, from a single instance to multi-region
deployments with traffic distribution groups.

## Internal FAQ

### Why are we doing this?

`AWS::Connect` is among the largest AWS namespaces with no L2 support at all. The cost falls in three
places: IAM, where instance-scoped ARNs are genuinely hard to get right; cross-resource references,
which are bare strings today; and the associations CloudFormation does not express declaratively.

### Why should we _not_ do this?

1. **Size.** 37 constructs in one module is a large API surface to review and maintain.
2. **The namespace grows fast.** It gained `DataLakeAssociation`, `Metric`, `TestCase` and the
   `DataTable` family within two months of this RFC being drafted — roughly seven new types per
   quarter across the Connect Customer family. Alpha absorbs that; a stable module would not.
3. **Some configuration is imperative.** User hierarchy and instance storage are shaped by APIs
   rather than by resources, and map awkwardly onto declarative constructs.
4. **The status quo works.** L1s cover the whole namespace today.

### What is the technical solution (design) of this feature?

**Resource interfaces.** Each construct implements a handwritten resource interface extending
`cdk.IResource` and that resource's autogenerated reference interface
*[awslint:construct-interface]*. The reference interfaces come from the build system and are
deliberately not declared here: `IInstanceRef` carries `instanceRef: InstanceReference`, and
`InstanceReference` carries `instanceArn`. Resource interfaces therefore declare only the
*additional* CloudFormation attributes, each tagged `@attribute`.

```ts
/**
 * A Connect Customer instance.
 *
 * The ARN is reached through `IInstanceRef`.
 */
export interface IInstance extends cdk.IResource, IInstanceRef {
  /** The ARN of the instance. @attribute Arn */
  readonly instanceArn: string;

  /** The identifier of the instance. @attribute Id */
  readonly instanceId: string;

  /** When the instance was created. @attribute CreatedTime */
  readonly instanceCreatedTime: string;

  /** The state of the instance. @attribute InstanceStatus */
  readonly instanceStatus: string;

  /** The service role used by the instance. @attribute ServiceRole */
  readonly instanceServiceRole: string;

  /** Grant permissions on this instance. */
  readonly grants: InstanceGrants;

  /** CloudWatch metrics emitted by this instance. */
  readonly metrics: InstanceMetrics;

  /** Associate another service with this instance. */
  addIntegration(id: string, options: IntegrationAssociationOptions): IntegrationAssociation;
}

/**
 * A Connect Customer queue.
 *
 * `AWS::Connect::Queue` vends no queue id. A queue is addressed by ARN or by
 * name, never by an id the resource does not produce.
 */
export interface IQueue extends cdk.IResource, IQueueRef {
  /** The ARN of the queue. @attribute QueueArn */
  readonly queueArn: string;

  /** The type of the queue. @attribute Type */
  readonly queueType: string;

  /** Grant permissions on this queue. */
  readonly grants: QueueGrants;

  /** CloudWatch metrics emitted by this queue. */
  readonly metrics: QueueMetrics;
}

/**
 * A Connect Customer contact flow.
 *
 * `AWS::Connect::ContactFlow` vends one attribute, which `IContactFlowRef`
 * already carries, so consumers should accept `IContactFlowRef`
 * *[awslint:prefer-ref-interface]*.
 */
export interface IContactFlow extends cdk.IResource, IContactFlowRef {}
```

**The attribute surface is uneven, which is the main reason to state the interfaces explicitly.**
Verified against the generated L1s, not the documentation:

| Resource | `Ref` returns | Additional `Fn::GetAtt` attributes |
| --- | --- | --- |
| `AWS::Connect::Instance` | instance id | `Arn`, `Id`, `CreatedTime`, `InstanceStatus`, `ServiceRole` |
| `AWS::Connect::Queue` | queue name | `QueueArn`, `Type`, `LastModifiedTime`, `LastModifiedRegion` |
| `AWS::Connect::ContactFlow` | flow name | `ContactFlowArn` |

Queue having no id is absorbed by the L2 rather than passed to the customer. The `Instance` row
carries a live discrepancy worth flagging to the CDK team: the generated `CfnInstance.instanceRef`
getter returns `{ instanceArn: this.ref }`, but `Ref` on this resource returns the instance *id*, and
`attrArn` is a separate `getAtt("Arn")`. The L2 sources `instanceArn` from `attrArn` and builds its
own `instanceRef`, rather than delegating to a reference that carries an id in a field named for an
ARN. This looks like a codegen bug and is reported separately.

**Stateful resources.** `Instance` carries the `@stateful` annotation and a `removalPolicy` prop
defaulting to `RemovalPolicy.RETAIN` *[awslint:state-annotation, awslint:state-removal-policy-prop]*;
an instance holds contact records, recordings and user configuration. Every other construct in this
module is annotated `@stateless`.

**Props take reference interfaces, and the L1s are inconsistent about it.** `QueueProps.instance` is
typed `IInstanceRef`, not `IInstance` and not `string` *[awslint:prefer-ref-interface]*. On its own
that is only consistency with the L1, which already accepts a reference: counted at commit
`730b2eec`, 12 of the 37 generated props interfaces type `instanceArn` as
`connectRefs.IInstanceRef | string` — `ContactFlow`, `ContactFlowModule`, `EvaluationForm`,
`HoursOfOperation`, `InstanceStorageConfig`, `Prompt`, `Queue`, `QuickConnect`, `RoutingProfile`,
`SecurityProfile`, `UserHierarchyGroup`, `View`. The other 15 that take an instance — including
`User`, `Workspace`, `EmailAddress`, `Notification`, `PredefinedAttribute`, `Rule` and `AgentStatus` —
type it as a plain `string`. The value the L2 adds here is uniformity: every construct in the module
takes `IInstanceRef`, so a customer never has to know which half of the namespace they are in.

**Enum-like classes where the service's value set is open.** `Permission`, `Channel` and
`IntegrationType` are enum-like classes with static members and an `of()` escape hatch; Connect
Customer adds values between CDK releases.

**Grants and metrics are Facades** exposed as readonly properties, not members of the resource
interfaces *[awslint:no-grants]*.

```ts
class InstanceGrants {
  static fromInstance(instance: IInstanceRef): InstanceGrants;
  startOutboundContact(grantee: iam.IGrantable): iam.Grant;
  manageContactAttributes(grantee: iam.IGrantable): iam.Grant;
  describe(grantee: iam.IGrantable): iam.Grant;
}
```

### How are features decomposed into building blocks?

Produced by the `mixin-analysis` procedure against the
[Mixins, Facades and Traits guidelines](https://github.com/aws/aws-cdk/blob/main/docs/MIXINS_DESIGN_GUIDELINES.md).
All **236** L1 properties across the 37 generated resources are accounted for; the full
property-by-property table is in the analysis report.

| Feature | Building Block | Reasoning |
| --- | --- | --- |
| Queue quick connects | Mixin (hand-written) | Additive array; `combine()` would replace it |
| Queue additional email addresses | Mixin (hand-written) | Additive array |
| Routing profile queues | Mixin (hand-written) | Additive array; duplicates are intentional per service docs |
| Routing profile manual assignment queues | Mixin (hand-written) | Additive array; rejects `VOICE` |
| Security profile permissions | Mixin (hand-written) | Additive array |
| Security profile applications | Mixin (hand-written) | Additive array |
| Security profile allowed flow modules | Mixin (hand-written) | Additive array |
| Security profile access control | Mixin (hand-written) | Three additive arrays, one service concept |
| User proficiencies | Mixin (hand-written) | Additive array; `level` validated 1–5 |
| Hours of operation hierarchy | Mixin (hand-written) | Two additive arrays, one service concept |
| Hours of operation overrides | Mixin (hand-written) | Additive array; date range validated |
| Workspace associations | Mixin (hand-written) | Additive array |
| Email address aliases | Mixin (hand-written) | Additive array |
| Notification recipients | Mixin (hand-written) | Additive array |
| Predefined attribute purposes | Mixin (hand-written) | Additive array |
| Grants, all resources | Facade | Serves an external consumer (the grantee) |
| Metrics, all resources | Facade | Serves an external consumer (the operator) |
| Instance feature toggles (13 `Attributes` members) | CfnPropsMixin | Property pass-through; mixins cannot change optionality or defaults, and `inboundCalls` / `outboundCalls` are required and defaulted |
| Per-channel configs (`phoneNumberConfigs`, `autoAcceptConfigs` and siblings) | L2 props | Arrays keyed by a required `channel`, not peers — an additive merge would produce an invalid resource |
| Resource-constituting collections (`pages`, `media`, `fields`, `defaults`) | L2 props | Define the resource rather than extend it |
| Required arrays (`HoursOfOperation.config`, `User.securityProfileArns`, `EvaluationForm.items`, `View.actions`, `RoutingProfile.mediaConcurrencies`) | L2 props | Mixins cannot change optionality. `mediaConcurrencies` is both required and channel-keyed; it is counted here, not above |
| Tags, 25 properties | TagManager | Handled by CDK |
| 179 further scalar and nested properties | CfnPropsMixin | Pure pass-through |

See Appendix D: Proposed Mixin Interfaces for full interface definitions.

Features classified as "CfnPropsMixin" use `CfnPropsMixin` from `aws-cdk-lib/core/lib/helpers-internal`
in L2 glue code:

```ts
// In the Instance constructor — simple property pass-through, no hand-written mixin needed
resource.with(new CfnPropsMixin(CfnInstance, {
  attributes: {
    inboundCalls: props.inboundCalls ?? true,
    outboundCalls: props.outboundCalls ?? true,
    contactLens: props.contactLens,
  },
}));
```

The typed `CfnXxxPropsMixin` classes from `@aws-cdk/cfn-property-mixins` are for end-user code only;
`aws-cdk-lib` cannot import that package.

**No existing mixin covers any `AWS::Connect` resource.** The only one that exists is a generated
EventBridge events mixin in `@aws-cdk/mixins-preview`, which RFC 1022 also identifies as the single
experimental Connect Customer mixin. The generated `Cfn*PropsMixin` classes are a build artifact of
`@aws-cdk/cfn-property-mixins` and are not committed.

**Two decisions depart from one mixin per L1 property**, and the Bar Raiser should push back if either
reads wrong. `SecurityProfileAccessControl` owns `allowedAccessControlTags`,
`tagRestrictedResources` and `hierarchyRestrictedResources`; `HoursOfOperationHierarchy` owns
`parentHoursOfOperations` and `childHoursOfOperations`. In both cases the service documentation treats
the group as one concept, and splitting them would make a customer apply three objects, or two, to
express one intent.

**Two collections are typed as primitives rather than construct references**, which the construct
interface guideline would rather they were not. `WorkspaceAssociations` takes ARN strings and
`NotificationRecipients` takes recipient strings; `SecurityProfileAllowedFlowModules` and
`UserProficiencies` reference a flow module and a predefined attribute by identifier. The L1 wants
an id or a name, while the available reference interface carries an ARN, and Connect Customer's
nested ARN form — `…:instance/<instanceId>/flow-module/<moduleId>` — does not split cleanly under
`ArnFormat.SLASH_RESOURCE_NAME`. Taking the reference and deriving the identifier inside `applyTo`
is the compliant alternative and should be settled before implementation.

### Is this a breaking change?

No. New module, no existing API changed.

### What alternative solutions did you consider?

**One module for the whole Connect Customer family.** Rejected. CDK is one module per CloudFormation
namespace, and it would bloat the dependency for customers who use only core Connect Customer.

**One RFC for all four namespaces.** Rejected after drafting it. 71 resource types in one review is
a single point of blockage: a question about Customer Profiles stalls Connect Customer. Splitting
costs the unified integration model (see below) and buys independent review and release.

**A typed cross-module integration interface (`IConnectIntegrable`) in v1.** Deferred. It is the one
piece of API that would couple this module to its siblings and force a review order on them. The
string-ARN form of `addIntegration` is less elegant and available immediately; the typed form is
additive. Open issue 4.

**Props rather than mixins for the additive collections.** Rejected, and this is the decision the
mixin analysis turned on. A `queues: RoutingProfileQueue[]` prop reads more naturally than
`.with(new RoutingProfileQueues([...]))`, and it is what the first draft of this RFC proposed. It
cannot append: a customer who wants to add one queue to a profile defined in another file has to
restate the whole array, and the generated `CfnPropsMixin` cannot help because `combine()` overrides
arrays. 18 of the 27 optional arrays in this namespace are collections a customer will extend —
grouped into the 15 mixins above — so the mixin form is the one that composes.

**All 27 optional arrays as mixins.** Rejected. The other nine are either keyed by channel, so
appending a second entry for the same channel produces an invalid resource, or they constitute the
resource rather than extend it. A mixin over those would be a worse prop.

**Map-shaped props for the per-channel configs.** Not in this RFC, but it is the recommended
alternative for `phoneNumberConfigs`, `autoAcceptConfigs` and their siblings: those arrays exist only
because CloudFormation has no map type, and a map keyed by `Channel` makes the per-channel uniqueness
a type-level fact. Worth deciding with the Bar Raiser; it is additive either way.

**Contact flow authoring in this module.** Rejected, and now moot:
[RFC 1022](https://github.com/aws/aws-cdk-rfcs/pull/1025) proposes
`@aws-cdk/aws-connect-flow-builder-alpha` for flow content and explicitly defers the `ContactFlow` and
`ContactFlowModule` resource L2s to this module. The seam is the `content` string, so neither module
depends on the other.

### What are the drawbacks of this solution?

1. **37 constructs and 15 mixins** is a large surface to review in one pass.
2. **`addIntegration` takes an ARN string**, so a mistyped target is a deploy failure rather than a
   compile error, until open issue 4 is settled.
3. **Mixins are a newer pattern and the discoverability is worse than props.** A customer reading
   `RoutingProfileProps` will not find `queues` there and has to know to look for a mixin. The README
   points at the Mixins section from the routing profile example for exactly this reason.
4. **The module lags the service.** New resource types need a CDK release; the escape hatch is the L1.
5. **Splitting the RFCs means no single document shows the whole Connect Customer family.** The
   integration model is described here and referenced from the siblings.
6. **Two resource types are not covered at all.** `UseCase` and `Vocabulary` have no generated L1.

### What is the high-level project plan?

Dates are anchored to **T0 = this RFC is merged**, not to a calendar, because an earlier draft of
this plan expressed its schedule in absolute dates and silently expired.

| Phase | Work | Duration |
| --- | --- | --- |
| **1** | `Instance`, `Queue`, `RoutingProfile`, `HoursOfOperation`, `ContactFlow`, `ContactFlowVersion`, `ContactFlowModule`, `ContactFlowModuleVersion`, `ContactFlowModuleAlias`, `PhoneNumber`, `User`, `SecurityProfile`, `QuickConnect`, and the 11 mixins over those resources | 5 weeks |
| **2** | `Rule`, `AgentStatus`, `Prompt`, `EvaluationForm`, `TaskTemplate`, `View` + `ViewVersion`, `PredefinedAttribute`, `TestCase`, `Metric`, and `PredefinedAttributePurposes` | 3 weeks |
| **3** | `IntegrationAssociation`, `DataLakeAssociation`, `InstanceStorageConfig`, `SecurityKey`, `ApprovedOrigin`, `UserHierarchyGroup`, `UserHierarchyStructure`, `TrafficDistributionGroup` | 3 weeks |
| **4** | `DataTable` + `DataTableAttribute` + `DataTableRecord`, `EmailAddress`, `Notification`, `Workspace`, and their 3 mixins | 2 weeks |

`UseCase` and `Vocabulary` are added when codegen produces their L1s.

Each phase lands as its own pull request with unit tests, integration tests and README sections, so
review is incremental rather than one 37-resource drop.

The Connect Customer team owns the module. When the namespace gains a resource type, the team adds it.

### Are there any open issues that need to be addressed later?

1. **`AWS::Connect::Metric` collides with the `metrics` Facade.** The namespace contains a resource
   type named `Metric` that configures Connect Customer's own metric definitions, while this module
   exposes CloudWatch metrics through `queue.metrics.*`. A construct named `Metric` would sit
   confusingly beside `cloudwatch.Metric` and beside the Facade. Needs a disambiguating name decided
   before the construct is written.
2. **Named methods for the instance feature toggles**, for example `instance.enableContactLens()`, on
   top of the props in this RFC.
3. **`UserHierarchyStructure` is five levels of nesting.** Flat or nested props is undecided.
4. **A typed integration interface.** `addIntegration` takes an ARN string today.
   *[awslint:integrations-in-single-module]* requires every implementation of an integration interface
   to live in one module named `aws-xxx-yyy` — precedents are `aws-lambda-event-sources`,
   `aws-s3-notifications` and the `aws-pipes-sources`/`-targets` family. Read literally, typed
   integrations for Cases, Customer Profiles and Wisdom belong in a fifth module,
   `aws-connect-integrations`, rather than in each service module. That also points every dependency
   arrow into one place instead of making each satellite depend on `aws-connect`. Worth deciding with
   the API Bar Raiser.
5. **`DataTableRecord` models data, not infrastructure.** Managing individual records through stack
   lifecycle has surprising deletion semantics. It may be better left L1-only.
6. **EventBridge helpers.** Connect Customer publishes contact and agent events;
   `onContactConnected()` style helpers are not in this RFC. `@aws-cdk/mixins-preview` already
   carries a generated Connect Customer events mixin, so the question is whether this module should
   surface it.
7. **Construct references for the four identifier-typed mixin collections**, described under feature
   decomposition.
8. **`Instance` auto-mute agent on hold** is a shipped console feature and is in the CloudFormation
   documentation, but `AttributesProperty` has only 13 members at commit `730b2eec` and
   `autoMuteAgentOnHold` is absent. No construct can cover a property outside the L1 spec; it is added
   when the spec is.
9. **How to express 264 security profile permissions.** Two bare strings plus 262 of the form
   `Resource.Action` over 104 resources and 39 actions. Three shapes, none obviously right. A flat
   enum-like class means 264 static members (`Permission.QUEUES_VIEW`), which is a large generated
   surface but gives autocomplete the whole set. A composed form
   (`Permission.of('Queues', Action.VIEW)`) is small but lets you name a pair the service rejects,
   because the actions are not uniform across resources — `Queues` has `EnableAndDisable`,
   `AccessMetrics` has `RealTimeMetrics`, and most resources have neither. Generating the members from
   the service's own list keeps them honest but needs a source the CDK build can read, and that list
   is documentation today, not an API. Worth deciding with the API Bar Raiser before `SecurityProfile`
   is written. `of()` is the escape hatch whichever shape wins.

## Appendix

### A. Prototype status

The module is implemented in an `aws/aws-cdk` checkout pinned to `730b2eec`, the same commit
`@aws-cdk/aws-connect-flow-builder-alpha` is developed against, so the two compose in one checkout.

**Built so far:** the package scaffold, module configuration, and the `Instance` construct with
`IInstance`, `InstanceBase`, `IdentityManagementType`, the thirteen feature-toggle props, validation
of the `EXISTING_DIRECTORY` / `CONNECT_MANAGED`-`SAML` split, and `RETAIN` by default. `tsc --noEmit`
is clean on that one construct.

**Not built:** the other 36 constructs, all 15 mixins, the grants and metrics Facades, unit tests,
README rosetta examples and integration tests. `awslint` and `jsii` have not been run against the
module at all, so none of the awslint rules cited in this RFC have been machine-checked — they are
read from `DESIGN_GUIDELINES.md` and applied by hand. The mixin interfaces in Appendix D are proposed
shapes, not compiled code.

Writing the one construct against the generated code rather than the documentation corrected two
things that would otherwise have shipped. `AttributesProperty` has thirteen members at this commit,
not the fourteen the CloudFormation documentation lists — `AutoMuteAgentOnHold` is absent. And
`CfnInstance.instanceRef` returns `{ instanceArn: this.ref }` while `Ref` returns the instance id, so
the generated reference carries an id in a field named for an ARN.

### B. CloudFormation resource coverage

Verified against the CloudFormation Template Reference on 2026-11-30 and against the generated L1s at
commit `730b2eec`.

| Namespace | Documented | Generated L1s | Covered here |
| --- | --- | --- | --- |
| `AWS::Connect` | 39 | 37 | **37**, including `ContactFlow` and `ContactFlowModule`, which RFC 1022 defers here |
| `AWS::Cases` | 7 | 6 | its own RFC |
| `AWS::CustomerProfiles` | 11 | 9 | its own RFC |
| `AWS::Wisdom` | 14 | 12 | its own RFC |

`AWS::Connect::UseCase` and `AWS::Connect::Vocabulary` are documented by CloudFormation but have no
`CfnUseCase` or `CfnVocabulary` class, no props interface and no `CFN_RESOURCE_TYPE_NAME` anywhere in
`aws-connect`. An L2 needs an L1 to wrap, so both are out of scope until codegen catches up. This RFC
claims namespace-complete coverage of what is *generated*, not of what is documented.

The same gap runs through the whole family, which is why the table carries both counts: every sibling
namespace has documented resource types with no generated L1 either, so each sibling RFC has to state
its own coverage against codegen rather than against the documentation. The module names are
`aws-cases`, `aws-customerprofiles` and `aws-wisdom`; at this commit codegen spells the Cases
namespace `AWS::Cases`, and every generated Cases L1 links to an `aws-resource-cases-*`
documentation anchor.

### C. Integration model reference

| Target | CloudFormation mechanism | This module |
| --- | --- | --- |
| Cases domain | `AWS::Connect::IntegrationAssociation`, type `CASES_DOMAIN` | `instance.addIntegration` |
| Wisdom assistant | `AWS::Connect::IntegrationAssociation`, type `WISDOM_ASSISTANT` | `instance.addIntegration` |
| Lex bot | `AWS::Connect::IntegrationAssociation`, type `LEX_BOT` | `instance.addIntegration` |
| Lambda function | `AWS::Connect::IntegrationAssociation`, type `LAMBDA_FUNCTION` | `instance.addIntegration` |
| Customer Profiles domain | `AWS::CustomerProfiles::Integration`, `Uri` = instance ARN | the Customer Profiles module, from its own side |

Customer Profiles is the exception: its association is a `AWS::CustomerProfiles` resource, so it is
created from that module rather than this one. That asymmetry is CloudFormation's, and open issue 4 is
where it gets hidden from the customer.

### D. Proposed Mixin Interfaces

Shapes only — none of this is compiled yet. `Mixin` is the abstract base from `aws-cdk-lib`. Every
mixin below rejects an empty collection at construction, and every `applyTo` reads the existing array
and writes `[...existing, ...added]` rather than replacing it, so applying the same mixin twice adds
twice.

Nine files under `lib/mixins/`, each named after its resource, exported as
`export * as mixins from './mixins'`: `queue.ts` (2), `routing-profile.ts` (2),
`security-profile.ts` (4), `user.ts` (1), `hours-of-operation.ts` (2), `workspace.ts` (1),
`email-address.ts` (1), `notification.ts` (1), `predefined-attribute.ts` (1).

#### Queue

```ts
/**
 * Adds quick connects to a queue.
 *
 * Appends to the quick connects already configured rather than replacing them.
 * Applying this mixin twice with the same quick connect adds it twice; Amazon
 * Connect Customer rejects the duplicate at deployment.
 */
export class QueueQuickConnects extends Mixin {
  public constructor(quickConnects: IQuickConnectRef[]);
  // supports(): CfnQueue
  // applyTo(): appends to quickConnectArns
}

/** Adds email addresses to a queue, beyond the one in its outbound email configuration. */
export class QueueAdditionalEmailAddresses extends Mixin {
  public constructor(emailAddresses: IEmailAddressRef[]);
  // supports(): CfnQueue
  // applyTo(): appends { emailAddressArn } entries to additionalEmailAddresses
}
```

Both take reference interfaces rather than ARN strings *[awslint:props-no-arn-refs]*, and the CFN type
`EmailAddressProperty` is mapped inside `applyTo` so it never appears in the signature
*[awslint:props-no-cfn-types]*. "Additional" is kept against the "Concise" guideline because the word
is load-bearing: these are additional to the outbound-config address, which is the service's own term.

**Validation.** Constructor-time: reject an empty array. No apply-time or deferred validation. The
per-queue quick-connect quota is not knowable at synthesis.

#### RoutingProfile

```ts
/** Adds queues to a routing profile. Appends rather than replaces. */
export class RoutingProfileQueues extends Mixin {
  public constructor(queues: RoutingProfileQueue[]);
  // supports(): CfnRoutingProfile
  // applyTo(): appends to queueConfigs
}

/** A queue in a routing profile, with the channel it serves and its routing order. */
export interface RoutingProfileQueue {
  /** The queue to route contacts from. Maps to `queueReference.queueArn`. */
  readonly queue: IQueueRef;
  /** The channel this entry applies to. Maps to `queueReference.channel`. */
  readonly channel: Channel;
  /** The order contacts from this queue are handled in. Lower is higher priority. */
  readonly priority: number;
  /** Minimum time a contact waits in this queue before routing. Maps to `delay` (seconds). */
  readonly delay: Duration;
}

/** Adds manual assignment queues to a routing profile. Tasks, emails and chats only. */
export class RoutingProfileManualAssignmentQueues extends Mixin {
  public constructor(queues: RoutingProfileManualAssignmentQueue[]);
  // supports(): CfnRoutingProfile
  // applyTo(): appends to manualAssignmentQueueConfigs
}
```

`RoutingProfileQueue` is a required-together value object rather than four flattened props. That is
the exception `DESIGN_GUIDELINES.md` "Flat" carves out — *"if flattening the properties would force
you to add construction-time validation that throws when some — but not all — of them are set, group
them into a required-together object instead"* — and it is the same shape as the Glue
`workerConfiguration` example in that section. The L1's own `queueReference` nesting, which only
groups, is flattened away into `queue` and `channel`. `delay` is a `Duration`, so no unit suffix is
needed in the name.

**Validation.** Constructor-time: reject an empty array; reject a `priority` outside the range
Connect Customer accepts; for manual assignment, reject `Channel.VOICE`, which the console states is
unsupported.

#### SecurityProfile

```ts
/** Adds permissions to a security profile. */
export class SecurityProfilePermissions extends Mixin {
  public constructor(permissions: Permission[]);
  // supports(): CfnSecurityProfile — appends to permissions
}

/** Gives a security profile access to third-party applications. */
export class SecurityProfileApplications extends Mixin {
  public constructor(applications: SecurityProfileApplication[]);
  // supports(): CfnSecurityProfile — appends to applications
}

export interface SecurityProfileApplication {
  /** Namespace of the application. */
  readonly namespace: string;
  /**
   * Permissions the agent is granted on the application. Third-party
   * applications support only `ACCESS`; MCP servers take tool identifiers.
   */
  readonly permissions: string[];
  /**
   * The type of the application.
   * @default - the service default
   */
  readonly applicationType?: string;
}

/** Links flow modules to a security profile. */
export class SecurityProfileAllowedFlowModules extends Mixin {
  public constructor(flowModules: SecurityProfileFlowModule[]);
  // supports(): CfnSecurityProfile — appends to allowedFlowModules
}

export interface SecurityProfileFlowModule {
  /**
   * The identifier of the flow module. See open issue 7: the L1 wants an id,
   * while `IContactFlowModuleRef` carries an ARN.
   */
  readonly flowModuleId: string;
  /**
   * The type of the flow module.
   * @default - the service default
   */
  readonly flowModuleType?: string;
}

/** Restricts a security profile's access by tag or by agent hierarchy. */
export class SecurityProfileAccessControl extends Mixin {
  public constructor(props: SecurityProfileAccessControlProps);
  // supports(): CfnSecurityProfile — appends to all three arrays independently
}

export interface SecurityProfileAccessControlProps {
  /**
   * Tags that restrict which resources the profile can reach.
   * @default - no tag restrictions
   */
  readonly allowedAccessControlTags?: { [key: string]: string };
  /**
   * Resources the profile applies tag restrictions to.
   * @default - no resources are tag-restricted
   */
  readonly tagRestrictedResources?: string[];
  /**
   * Resources the profile applies hierarchy restrictions to. `User` is the only
   * resource name Connect Customer currently accepts.
   * @default - no resources are hierarchy-restricted
   */
  readonly hierarchyRestrictedResources?: string[];
}
```

`permissions` takes the `Permission` enum-like class because the L1 JSDoc points at a
service-maintained list that grows between CDK releases. `allowedAccessControlTags` takes a map so
`cdk.CfnTag` stays out of the public signature. `ApplicationProperty.type` and
`FlowModuleProperty.type` stay `string`: their JSDoc gives no value set, so no enum-like class was
invented for them.

**Validation.** Constructor-time: reject empty collections; for `SecurityProfileAccessControl`, reject
all three props being absent, and reject any `hierarchyRestrictedResources` value other than `User`.

#### User

```ts
/** Adds proficiencies to a user. Appends rather than replaces. */
export class UserProficiencies extends Mixin {
  public constructor(proficiencies: UserProficiency[]);
  // supports(): CfnUser — appends to userProficiencies
}

/** A user's proficiency in a predefined attribute. */
export interface UserProficiency {
  /** Name of a predefined attribute present in the instance. */
  readonly attributeName: string;
  /** Value of a predefined attribute present in the instance. */
  readonly attributeValue: string;
  /** The level of the proficiency. Valid values are 1 to 5. */
  readonly level: number;
}
```

Required-together value object, same Flat exception as `RoutingProfileQueue`.

**Validation.** Constructor-time: reject an empty array; reject `level` outside 1–5, which the L1
JSDoc states exactly; reject duplicate name/value pairs within one application.

#### HoursOfOperation

```ts
/** Links an hours of operation into a hierarchy of parents and children. */
export class HoursOfOperationHierarchy extends Mixin {
  public constructor(props: HoursOfOperationHierarchyProps);
  // supports(): CfnHoursOfOperation
  // applyTo(): appends to parentHoursOfOperations and childHoursOfOperations
}

export interface HoursOfOperationHierarchyProps {
  /** @default - no parents */
  readonly parents?: IHoursOfOperationRef[];
  /** @default - no children */
  readonly children?: IHoursOfOperationRef[];
}

/** Adds overrides to an hours of operation, such as holiday hours. */
export class HoursOfOperationOverrides extends Mixin {
  public constructor(overrides: HoursOfOperationOverride[]);
  // supports(): CfnHoursOfOperation — appends to hoursOfOperationOverrides
}

export interface HoursOfOperationOverride {
  readonly overrideName: string;
  /** First date the override applies, as `YYYY-MM-DD`. */
  readonly effectiveFrom: string;
  /** Last date the override applies, as `YYYY-MM-DD`. */
  readonly effectiveTill: string;
  /** The days and times the override replaces. */
  readonly config: HoursOfOperationOverrideConfig[];
  /** @default - no description */
  readonly description?: string;
}

/** The days and times an override replaces, shared with `HoursOfOperationProps.config`. */
export interface HoursOfOperationOverrideConfig {
  readonly day: Day;
  readonly startTime: TimeOfDay;
  readonly endTime: TimeOfDay;
}
```

**Validation.** Constructor-time: reject empty collections; reject both `parents` and `children` being
absent; reject `effectiveFrom` later than `effectiveTill`; reject an empty override `config`.

#### Single-collection mixins

```ts
/** Associates resources with an agent workspace. */
export class WorkspaceAssociations extends Mixin {
  /** @param associations ARNs of resources to associate with the workspace. */
  public constructor(associations: string[]);
  // supports(): CfnWorkspace — appends to associations
}

/** Adds alias addresses that deliver to one email address resource. */
export class EmailAddressAliases extends Mixin {
  public constructor(aliases: IEmailAddressRef[]);
  // supports(): CfnEmailAddress — appends to aliasConfigurations
}

/** Adds recipients to a notification. */
export class NotificationRecipients extends Mixin {
  public constructor(recipients: string[]);
  // supports(): CfnNotification — appends to recipients
}

/**
 * Categorizes a predefined attribute so it appears in specific UI elements
 * across the Connect Customer admin website.
 */
export class PredefinedAttributePurposes extends Mixin {
  public constructor(purposes: string[]);
  // supports(): CfnPredefinedAttribute — appends to purposes
}
```

**Validation.** All four: reject an empty array at construction. No apply-time or deferred validation.
