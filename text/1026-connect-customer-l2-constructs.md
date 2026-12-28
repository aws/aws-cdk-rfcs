# Amazon Connect Customer L2 Constructs

* **Original Author(s):**: @jbeale
* **Tracking Issue**: #1026
* **API Bar Raiser**: @TBD

Connect Customer has 39 CloudFormation resource types and no L2 constructs. Customers build contact
centres from L1s: instance-scoped IAM ARNs assembled by hand, raw property bags with no defaults or
validation, and no typed path between an instance and the resources that hang off it. This RFC
proposes `@aws-cdk/aws-connect-alpha`, L2 constructs for all 39 resource types in the `AWS::Connect`
namespace.

**On the name.** Amazon Connect Customer is the current name for the product previously called Amazon
Connect; "Amazon Connect" now refers to a set of agentic AI solutions for different business
functions, of which Connect Customer is the contact centre one. The CloudFormation namespace is
unchanged and is still `AWS::Connect`, so the module is `aws-connect-alpha`: CDK module names follow
the CloudFormation namespace rather than the product name, which is what keeps them stable across
rebranding. This RFC uses "Connect Customer" for the product and `AWS::Connect` for the namespace,
and they are not expected to converge.

Three sibling modules are proposed separately, so that each can be reviewed and released on its own:
Connect Customer Cases, Customer Profiles, and the `AWS::Wisdom` namespace behind AI agents for
real-time assistance, the feature previously branded Amazon Q in Connect. Contact flow *content* is
[RFC 1022](https://github.com/aws/aws-cdk-rfcs/pull/1025), approved by @otaviomacedo on 2026-12-17.
This RFC follows 1022's decisions wherever the two touch: the same validation rules, the same typed
values for resources, and an integration API that 1022's planned opt-in Mixin can call.

Every count, property name and type in this document was read from the generated L1s in
**`aws-cdk-lib` 2.278.0**, published 2026-11-20. Appendix A records what the prototype was built
against, which is an older commit.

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

`inboundCalls` and `outboundCalls` default to `true`. The other twelve entries of the required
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
  description: 'Agents handling general support contacts',
  defaultOutboundQueue: supportQueue,
  mediaConcurrencies: [
    { channel: connect.Channel.VOICE, concurrency: 1 },
    { channel: connect.Channel.CHAT, concurrency: 3 },
  ],
});
```

`description` is passed because `AWS::Connect::RoutingProfile` requires it. The L2 keeps it required
rather than inventing a default, since a routing profile's description is operator-facing text no
default can be right about.

The queues a routing profile draws from are added with a mixin rather than a constructor prop — see
[Mixins](#mixins).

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
  content: connectflows.FlowContent.forFlow(greeting).render(),
});
```

Actions in a flow refer to resources through RFC 1022's typed value classes, and the L2s in this
module are what those values are built from:

```ts
// Passed to any action parameter that takes a queue, such as the target queue of
// UpdateContactTargetQueue.
const supportTarget = connectflows.QueueValue.fromQueue(supportQueue);
```

The factory name is illustrative. RFC 1022 gives each value class a `fromXxx(ref)` factory and
spells out one of them, `LambdaFunctionValue.fromFunction`; the final names are 1022's to choose.
The value classes that take resources from this module are:

| RFC 1022 value class | Built from | Implemented by |
| --- | --- | --- |
| `ContactFlowValue` | `IContactFlowRef` | `ContactFlow` |
| `FlowModuleValue` | `IContactFlowModuleRef` | `ContactFlowModule` |
| `HoursOfOperationValue` | `IHoursOfOperationRef` | `HoursOfOperation` |
| `QueueValue` | `IQueueRef` | `Queue` |
| `AgentValue` | `IUserRef` | `User` |
| `PromptValue` | `IPromptRef` | `Prompt` |
| `ViewValue` | `IViewRef` | `View` |
| `TaskTemplateValue` | `ITaskTemplateRef` | `TaskTemplate` |
| `DataTableReferenceValue` | `IDataTableRef` | `DataTable` |

Every `I*Ref` in that table is generated in `aws-cdk-lib`, not declared by either module. Each L2
here implements its ref with the resource's full ARN, so a value built from an L2 and a value built
from the L1 carry the same thing. Neither module depends on the other: both depend on the generated
refs.

A flow you already hold as JSON needs no builder:

```ts
const imported = new connect.ContactFlow(this, 'ImportedFlow', {
  instance,
  contactFlowName: 'Exported From Designer',
  type: connect.ContactFlowType.CONTACT_FLOW,
  content: readFileSync('./flows/main-inbound.json', 'utf-8'),
});
```

A flow module can also be made invocable from outside a flow, which is the module's
`ExternalInvocationConfiguration`:

```ts
declare const callbackSteps: connectflows.NonTerminalAction;

new connect.ContactFlowModule(this, 'CallbackModule', {
  instance,
  contactFlowModuleName: 'Schedule Callback',
  content: connectflows.FlowContent.forModule(callbackSteps).render(),
  externalInvocation: true,
});
```

RFC 1022 lists external invocation among its open issues as available through the L1; it belongs
here because it is a property of `AWS::Connect::ContactFlowModule`, not of the module's content. The
L1 property is a struct with one member, `enabled`, so the L2 exposes it as a boolean that defaults to
`false`, which matches leaving the property unset.

#### Phone numbers, users and security

```ts
const phoneNumber = new connect.PhoneNumber(this, 'MainLine', {
  target: instance,
  type: connect.PhoneNumberType.TOLL_FREE,
  countryCode: 'US',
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

`PhoneNumber` takes a `target`, not a contact flow. `AWS::Connect::PhoneNumber` has seven properties
and none of them attaches a flow: `TargetArn` points at an instance **or** a traffic distribution
group, and associating a number with a flow is the `AssociatePhoneNumberContactFlow` API, with no
CloudFormation equivalent. Open issue 9 covers whether this module should ship a custom resource for
it. `target` is typed to accept either target kind.

`PhoneNumber` is annotated `@stateful` with a `removalPolicy` prop: destroying the stack releases the
claimed number, and reclaiming the same number afterwards is not guaranteed.

A security profile's permissions are added with the `SecurityProfilePermissions` mixin rather than a
constructor prop — see [Mixins](#mixins).

`Permission`, `Channel` and `IntegrationType` are enum-like classes rather than enums, so an
unrecognized value does not need a CDK release *[awslint:no-unrecognized-enums]*:

```ts
connect.Permission.of('Queues.View');
```

`Permission` is the one that makes this load-bearing. Connect Customer documents **264** security
profile permissions: two bare strings, `BasicAgentAccess` and `OutboundCallAccess`, plus 262 of the
form `Resource.Action` over 104 resources and 39 actions — `Queues.View`, `HoursOfOperation.Edit`,
`AccessMetrics.RealTimeMetrics`, `QConnectAIAgents.Create`. The class ships static members for the
commonly used subset, and `of()` accepts any string without checking it, because the service is
the authority on which permissions exist. Open issue 8 settles how many members to ship.

#### Associating other services with the instance

`AWS::Connect::IntegrationAssociation` is how Cases, Wisdom assistants, Lex bots and Lambda
functions attach to an instance. It is an `AWS::Connect` resource, so it lives here, and each target
has a typed factory:

```ts
declare const lookupFn: lambda.IFunction;
declare const botAlias: lex.CfnBotAlias;
declare const casesDomain: cases.CfnDomain;
declare const assistant: wisdom.CfnAssistant;

instance.addIntegration(connect.IntegrationTarget.fromFunction(lookupFn));
instance.addIntegration(connect.IntegrationTarget.fromBotAlias(botAlias));
instance.addIntegration(connect.IntegrationTarget.fromCasesDomain(casesDomain));
instance.addIntegration(connect.IntegrationTarget.fromAssistant(assistant));

// Escape hatch for a target type this release does not name:
instance.addIntegration(connect.IntegrationTarget.fromArn(
  connect.IntegrationType.of('NEW_TYPE'), 'arn:aws:...'));
```

| Factory | Takes | `IntegrationType` | Also creates |
| --- | --- | --- | --- |
| `fromFunction` | `lambda.IFunctionRef` | `LAMBDA_FUNCTION` | the `lambda:InvokeFunction` permission for `connect.amazonaws.com`, with the instance ARN as source |
| `fromBotAlias` | `lex.IBotAliasRef` | `LEX_BOT` | — |
| `fromCasesDomain` | `cases.IDomainRef` | `CASES_DOMAIN` | — |
| `fromAssistant` | `wisdom.IAssistantRef` | `WISDOM_ASSISTANT` | — |
| `fromArn` | an `IntegrationType` and an ARN string | the one given | — |

All four refs are generated in `aws-cdk-lib`, so typing the targets adds no dependency on the
sibling Cases or Wisdom alpha modules, or on any order in which they are reviewed. An earlier draft
took a bare ARN string to avoid exactly that coupling; the generated refs remove the reason.

**`addIntegration` is safe to call twice.** A second call for the same instance and target returns
the association the first call created instead of adding another. Targets are matched by the ref
object they were built from, or by the string passed to `fromArn`, because ARNs are usually tokens
and cannot be compared by value at synthesis. This is what lets RFC 1022's planned opt-in Mixin,
`cfnFlow.with(content.integrations())`, associate every function a flow invokes by calling
`addIntegration` for each one. Two flows that invoke the same function then share one association.

Cases is the clearest case for the L2. The `AWS::Cases::Domain` documentation states that creating a
domain "will not associate your connect instance to Cases domain. Instead, use the Connect Customer
`CreateIntegrationAssociation` API" — CloudFormation offers no declarative path from the Cases side
at all. This construct is that path.

#### Grants

```ts
declare const processor: lambda.IFunction;

supportQueue.grants.read(processor);
instance.grants.startOutboundVoiceContact(processor);
instance.grants.manageContactAttributes(processor);
```

Grants are Facade classes exposed as a readonly property rather than methods on the resource
interface *[awslint:no-grants]*, which is what lets the same grant work against an L1 `CfnInstance`
as against the L2. Each method names a customer intent, not a wildcard: there is no `grants.all()`.
Each one also names a single API rather than a channel-ambiguous verb, because starting a contact is
four separate actions with four different resource requirements.

The resource column below was built one action at a time from the
[Service Authorization Reference for Amazon Connect](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonconnect.html),
read on 2026-12-07. A resource type marked `*` is required by the action; one without is optional.
`<instance>` is `arn:${Partition}:connect:${Region}:${Account}:instance/${InstanceId}`.

| Method | IAM action | Resource types in the reference | Resource the grant emits |
| --- | --- | --- | --- |
| `InstanceGrants.startOutboundVoiceContact` | `connect:StartOutboundVoiceContact` | none | `*` |
| `InstanceGrants.startChatContact` | `connect:StartChatContact` | `contact-flow*`, `contact` | `<instance>/contact-flow/*`, or the given flows |
| `InstanceGrants.startOutboundChatContact` | `connect:StartOutboundChatContact` | `contact-flow*`, `instance*`, `contact`, `phone-number` | `<instance>`, plus `<instance>/contact-flow/*` or the given flows |
| `InstanceGrants.startOutboundEmailContact` | `connect:StartOutboundEmailContact` | `contact-flow` | `<instance>/contact-flow/*`, or the given flows |
| `InstanceGrants.manageContactAttributes` | `connect:UpdateContactAttributes`, `connect:GetContactAttributes` | `contact*` | `<instance>/contact/*` |
| `InstanceGrants.describe` | `connect:DescribeInstance`, `connect:ListInstanceAttributes` | `instance*` | `<instance>` |
| `QueueGrants.read` | `connect:DescribeQueue` | `queue*` | the queue ARN |
| `QueueGrants.read` | `connect:ListQueues` | `wildcard-queue*` | `<instance>/queue/*` |

Three rows deserve a reader's attention.

- **`startOutboundVoiceContact` cannot be scoped.** The reference lists no resource type and no
  condition key for `StartOutboundVoiceContact`, so the only statement that authorizes it is
  `Resource: "*"`. The grant reaches every instance in the account, not just the one it is called on.
  The method stays, because starting an outbound call is the most common thing a Lambda behind
  Connect Customer does, and its JSDoc says in its first sentence that it is account-wide. Open
  issue 10 tracks it.
- **Chat is two actions, not one.** `StartChatContact` starts a chat a customer initiates — a website
  widget's backend — and `StartOutboundChatContact` starts one the contact centre initiates. Each
  gets its own method. Both are authorized against a **contact flow**, not against the instance, so
  `startChatContact`, `startOutboundChatContact` and `startOutboundEmailContact` take an optional
  `contactFlows?: IContactFlowRef[]` and default to every flow in the instance.
- **`QueueGrants.read` emits two statements.** `DescribeQueue` is authorized against the queue's own
  ARN; `ListQueues` is authorized only against the `wildcard-queue` resource,
  `<instance>/queue/*`, so a statement scoped to one queue's ARN would not authorize it. Listing is
  instance-wide by construction, and the grant says so.

The full method-to-action table for every construct is part of the implementation PR, not this RFC,
and each row of it is built from the reference the same way. The shape above is what the API Bar
Raiser is signing off.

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

const existingQueue = connect.Queue.fromQueueAttributes(this, 'ExistingQueue', {
  queueArn: 'arn:aws:connect:us-east-1:123456789012:instance/abc-123/queue/def-456',
  queueName: 'General Support',
});

existingQueue.metrics.contactsInQueue();
```

A queue takes `fromQueueAttributes` with both the ARN and the name, because Connect Customer's queue
metrics are dimensioned on `InstanceId`, `MetricGroup` and **`QueueName`** — never the ARN. The ARN's
last segment is the queue *id*, so the name cannot be derived from it. `fromQueueArn` also exists and
returns a queue whose `grants` work and whose `metrics` throw at synthesis with a message naming
`fromQueueAttributes`, rather than emitting an alarm wired to a dimension that will never report.

#### Ownership and drift

**A resource this module creates is owned by the CDK app.** Connect Customer is configured through
the admin website every day, by people who may never see the app's code, so the two sources of truth
need stating plainly.

CloudFormation compares the new template with the previous one, not with the resource as it stands.
A change made in the admin website therefore survives every deploy that leaves that resource's
template unchanged. When the resource does change in code, CloudFormation updates it from the
template, and the console change can be lost without a warning. Whether an update rewrites only the
properties that changed in the template, or every property the template declares, depends on the
resource's handler; this module does not assume either, and open issue 6 records the deploy test that
settles it for the resources below.

The risk is highest for the collections the mixins own, because they are what administrators edit by
hand:

| Collection | Typical console edit |
| --- | --- |
| Hours of operation overrides | A holiday closure added the week before |
| User proficiencies | An agent's skill level raised after training |
| Routing profile queues | A queue added to a profile during an incident |
| Security profile permissions | One permission granted to unblock someone |

A team that wants the admin website to own one of these should leave it out of the app: apply no
mixin for it, and treat the L2 as the owner of everything else on the resource. CloudFormation drift
detection reports such edits for resource types that support it.

#### What this module checks

Connect Customer validates a resource when CloudFormation creates or updates it, and it is the
authority on what a valid configuration is. This module follows the rules RFC 1022 adopted for the
same service:

| Tier | What it covers | In this module |
| --- | --- | --- |
| **Errors** at construction or synthesis | Mistakes the service cannot see, and values that can never be valid because of what a parameter means | See the list below |
| **Warnings** you can acknowledge | A current service limit that is stable and whose rejection is hard to debug | None. No limit on these resources meets both conditions, and each one the service rejects names the property it rejected |
| **Nothing** | Ranges, formats, quotas, combinations the service rejects, and feature-gated values | Routing priority and delay ranges, proficiency levels, the number of overrides on one hours of operation, single-value recurrence fields, the channels manual assignment accepts, the resources a hierarchy restriction accepts, override type and recurrence combinations, permission names |

The service's rules change without a CDK release, so a copy of them here would drift: it would
either reject configurations the service has started accepting or miss ones it has started
rejecting. Values that resolve later, such as tokens, are never checked.

Synthesis fails for:

- a duplicate created by applying a mixin more than once: the same quick connect on a queue, the same
  queue on the same channel of a routing profile, the same proficiency on a user, the same hierarchy
  link declared from both ends, or a second hierarchy group on one security profile, which is a single
  value and would otherwise silently replace the first;
- an empty collection passed to a mixin, which adds nothing and is always a mistake;
- an hours of operation override whose `effectiveFrom` is after its `effectiveTill`;
- a security profile hierarchy restriction with no hierarchy group, or a hierarchy group with no
  restricted resources, because each is meaningless without the other.

Repeated permissions are de-duplicated rather than rejected, because permissions are a set.

## Mixins

Connect Customer provides mixins that can be applied to L1 and L2 constructs to add optional
functionality. A mixin is applied with `.with()`, composes with other mixins, and can be applied more
than once.

**Every mixin here exists for typed inputs, not for merge behaviour.** The L1 properties these own
are collections of ARNs, raw second counts and open-ended strings. The mixins take `IQueueRef`,
`Duration`, `Permission` and `Channel`, and map them to the CFN shape inside `applyTo()`.
`CfnPropsMixin` is typed to the L1's own property shape, so it cannot accept a construct reference or
a `Duration`. The mixins check only what [What this module checks](#what-this-module-checks) lists;
ranges and other service rules are left to the service, as in RFC 1022.

Appending is **not** a reason. `CfnPropsMixin` already appends:

```ts
new CfnPropsMixin(CfnQueue, { quickConnectArns: [arn] }, {
  strategy: PropertyMergeStrategy.combine({ arrays: ArrayMergeStrategy.append() }),
});
```

`ArrayMergeStrategy` offers `replace()` (the `combine()` default), `append()`, `prepend()`,
`replaceByIndex()` and `replaceByKey(key)`. Each mixin below delegates its write to `CfnPropsMixin`
with `append()` rather than hand-rolling `[...existing, ...added]`, so the merge semantics are the
framework's and not this module's.

Because a mixin can be applied twice, appending is also what makes duplicates possible, so each mixin
that owns a collection adds a `node.addValidation()` check for the duplicates its own reapplication
can create. This is the module's analogue of RFC 1022 failing synthesis for a builder call that would
silently overwrite an earlier one: the mistake comes from the library's API, not from the service's
rules.

A mixin changes a construct in the **same CDK app**. It cannot reach a resource in another
deployment, and it cannot change a resource imported with a `from*` method.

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
order.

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

One entry is one queue on one channel. Giving a queue a different priority per channel means two
entries, which the admin guide describes as adding the queue twice. The same queue on the **same**
channel twice is a duplicate and fails at synthesis.

### RoutingProfileManualAssignmentQueues

Queues whose contacts an agent picks up manually rather than being routed to. The admin guide
documents manual assignment for tasks, emails and chats; the mixin does not check the channel,
because which channels support manual assignment is the service's to extend.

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

The permissions the profile grants. Repeated permissions are de-duplicated.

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
]));
```

### SecurityProfileApplications

Third-party applications and MCP servers the profile gives agents access to.

```ts
// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileApplications([{
    namespace: 'my-crm',
    applicationPermissions: ['ACCESS'],
    applicationType: connect.ApplicationType.THIRD_PARTY_APPLICATION,
  }]));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileApplications([{
    namespace: 'my-crm',
    applicationPermissions: ['ACCESS'],
    applicationType: connect.ApplicationType.THIRD_PARTY_APPLICATION,
  }]));
```

### SecurityProfileAllowedFlowModules

The flow modules linked to the profile.

```ts
declare const callbackModule: connect.IContactFlowModule;

// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileAllowedFlowModules([
    { flowModule: callbackModule },
  ]));

// Applied to L2:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileAllowedFlowModules([
    { flowModule: callbackModule },
  ]));
```

### SecurityProfileAccessControl

Restricts which resources the profile can reach, by resource tag or by agent hierarchy.

```ts
declare const supportTeam: connect.IUserHierarchyGroup;

// Applied to L1:
new connectlib.CfnSecurityProfile(this, 'L1Profile', { /* required props */ })
  .with(new connect.mixins.SecurityProfileAccessControl({
    allowedAccessControlTags: { Department: 'Support' },
    tagRestrictedResources: ['Queue'],
  }));

// Applied to L2, restricting by hierarchy instead:
new connect.SecurityProfile(this, 'Profile', { /* ... */ })
  .with(new connect.mixins.SecurityProfileAccessControl({
    hierarchyGroup: supportTeam,
    hierarchyRestrictedResources: ['User'],
  }));
```

This mixin owns four L1 properties, rather than one each, because tag-based and hierarchy-based
access control is one concept in the service documentation — see the Internal FAQ. The hierarchy
group is one of them: `hierarchyRestrictedResources` without
`allowedAccessControlHierarchyGroupId` restricts access to nothing in particular, so the mixin
rejects one without the other. Because that property is a single value and not a collection, applying
this mixin twice with two different hierarchy groups is an error rather than an append.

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
hierarchy link is one concept. Declaring the same link from both ends in one app is a duplicate and
fails at synthesis.

### HoursOfOperationOverrides

Replaces the normal hours for a date range, such as a public holiday.

```ts
// Applied to L1: closed all day on the fourth Thursday of every November.
new connectlib.CfnHoursOfOperation(this, 'L1Hours', { /* required props */ })
  .with(new connect.mixins.HoursOfOperationOverrides([{
    overrideName: 'Thanksgiving',
    overrideType: connect.HoursOfOperationOverrideType.CLOSED,
    effectiveFrom: '2027-01-01',
    effectiveTill: '2031-12-31',
    config: [{
      day: connect.Day.THURSDAY,
      startTime: connect.TimeOfDay.MIDNIGHT,
      endTime: connect.TimeOfDay.MIDNIGHT,
    }],
    recurrence: {
      frequency: connect.RecurrenceFrequency.YEARLY,
      byMonth: [11],
      byWeekdayOccurrence: [4],
    },
  }]));

// Applied to L2: open until 13:00 on Christmas Eve 2027 only.
new connect.HoursOfOperation(this, 'Hours', { /* ... */ })
  .with(new connect.mixins.HoursOfOperationOverrides([{
    overrideName: 'ChristmasEve2027',
    effectiveFrom: '2027-12-24',
    effectiveTill: '2027-12-24',
    config: [{
      day: connect.Day.FRIDAY,
      startTime: connect.TimeOfDay.of(8, 0),
      endTime: connect.TimeOfDay.of(13, 0),
    }],
  }]));
```

The three override types follow the admin guide's two ways of building a list of overrides, and the
API reference's description of `OverrideType`: "whether the override will be defined as a
*standard* or as a *recurring event*."

| Type | In the admin guide | Recurrence |
| --- | --- | --- |
| `STANDARD` (the default) | **Temporary hours**: "dates with non-standard hours that are not recurring and where the configured hours must supersede all other settings for that date/range" | Not a recurring event |
| `OPEN` | A **recurring event** during which operations are open | `recurrence` describes the pattern |
| `CLOSED` | A **recurring event** during which operations are closed | `recurrence` describes the pattern |

When overrides compete for the same date, the admin guide gives the order: closed recurring
overrides first, then open recurring overrides, then temporary hours, then the standard
day-of-the-week hours. Its own example is the one above: "because the recurring closed hours cover
the entire day, the other overrides and operating hours are ignored."

The mixin does not check which combinations of type, `config` and `recurrence` the service accepts.
Those are the service's rules, it rejects the ones it does not accept when the resource is created,
and they are free to change.

**Midnight is written `00:00`, at either end of a range.** The admin guide says "To specify
midnight, enter 12:00AM," and gives 10:00AM to 12:00AM as 14 hours: a range that runs to midnight
ends at `00:00`. `OverrideTimeSlice.Hours` accepts 0 to 23, so there is no `24:00` to write instead.
It follows that a range ending at `23:59` stops a minute short of midnight, which as a `CLOSED` range
leaves the last minute of the day open. `TimeOfDay.MIDNIGHT` names `00:00` so the whole-day range in
the Thanksgiving example reads as intended.

`config` is required because the L1's `overrideConfig` is required.

### WorkspaceAssociations

The resources an agent workspace surfaces.

```ts
// Applied to L1:
new connectlib.CfnWorkspace(this, 'L1Workspace', { /* required props */ })
  .with(new connect.mixins.WorkspaceAssociations([mainFlow]));

// Applied to L2:
new connect.Workspace(this, 'Workspace', { /* ... */ })
  .with(new connect.mixins.WorkspaceAssociations([mainFlow]));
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

This is the escape hatch for a service property that lands between CDK releases. It takes the same
`strategy` option as the internal `CfnPropsMixin`, so it can append to a collection as well as
replace one — pass `PropertyMergeStrategy.combine({ arrays: ArrayMergeStrategy.append() })` when you
mean to add to what a hand-written mixin above already set.

---

Ticking the box below indicates that the public API of this RFC has been signed-off by the API bar
raiser (the `status/api-approved` label was applied to the RFC pull request):

```
[ ] Signed-off by API Bar Raiser @xxxxx
```

## Public FAQ

### What are we launching today?

`@aws-cdk/aws-connect-alpha`, an experimental module with L2 constructs for all 39 resource types in
the `AWS::Connect` namespace: `Instance`, `Queue`, `RoutingProfile`, `ContactFlow` and
`ContactFlowModule`, `PhoneNumber`, `HoursOfOperation`, `User`, `SecurityProfile`, `QuickConnect`,
`Rule`, `IntegrationAssociation`, the `DataTable` family, `Workspace` and the rest — plus 14 mixins
and grants and metrics Facades. It adds no CloudFormation resource types and changes no existing
module.

### Why should I use this feature?

- **IAM that is correct by construction.** Connect Customer authorizes against instance-scoped ARNs
  that nest resource ids inside the instance ARN. Hand-written policies get this wrong quietly.
  `grants` builds them from the resource, one method per API rather than per wildcard.
- **The associations CloudFormation does not model.** Attaching Cases to an instance has no
  declarative CloudFormation path; `instance.addIntegration(IntegrationTarget.fromCasesDomain(...))`
  is one, and the same call associates Lambda functions, Lex bots and Wisdom assistants.
- **Typed references instead of ARN strings.** A queue's hours of operation, a user's routing profile,
  a workspace's associations and an integration's target are construct references, so a rename or
  deletion is a compile error rather than a deploy failure.
- **One set of references across resources and flows.** The same `Queue` or `ContactFlow` you
  create here is what you pass to the flow builder from RFC 1022, so a flow cannot point at a queue
  the stack does not define.
- **Metrics without ARN assembly.** `queue.metrics.contactsInQueue()` instead of constructing
  dimensions by hand — and an error at synthesis when the queue was imported without the name those
  dimensions need.

### Who is the target customer?

Any AWS customer deploying Connect Customer through the CDK, from a single instance to multi-region
deployments with traffic distribution groups.

## Internal FAQ

### Why are we doing this?

`AWS::Connect` is among the largest AWS namespaces with no L2 support at all. The cost falls in four
places: IAM, where instance-scoped ARNs are genuinely hard to get right; cross-resource references,
which are bare strings today; the associations CloudFormation does not express declaratively; and,
now that RFC 1022 builds flow content from typed references, the resources those references should
point at.

### Why should we _not_ do this?

1. **Size.** 39 constructs in one module is a large API surface to review and maintain.
2. **The namespace grows fast.** It gained `DataLakeAssociation`, `Metric`, `TestCase` and the
   `DataTable` family within two months of this RFC being drafted, and `UseCase` and `Vocabulary`
   gained L1s during the drafting itself — roughly seven new types per quarter across the Connect
   Customer family. Alpha absorbs that; a stable module would not.
3. **Some configuration is imperative.** User hierarchy and instance storage are shaped by APIs
   rather than by resources, and map awkwardly onto declarative constructs. So does attaching a
   phone number to a flow, which has no CloudFormation path at all.
4. **The status quo works.** L1s cover the whole namespace today.

### What is the technical solution (design) of this feature?

**Resource interfaces.** Each construct implements a handwritten resource interface extending
`cdk.IResource` and that resource's autogenerated reference interface
*[awslint:construct-interface]*. The reference interfaces come from the build system and are
deliberately not declared here: `IInstanceRef` carries `instanceRef: InstanceReference`, and
`InstanceReference` carries `instanceArn`. Resource interfaces therefore declare only the
*additional* CloudFormation attributes, each tagged `@attribute` — and only the ones an imported
resource can actually supply.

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

  /** Grant permissions on this instance. */
  readonly grants: InstanceGrants;

  /** CloudWatch metrics emitted by this instance. */
  readonly metrics: InstanceMetrics;

  /**
   * Associate another service with this instance. Returns the existing
   * association when the same target has already been added.
   */
  addIntegration(target: IntegrationTarget): IntegrationAssociation;
}

/** Something that can be associated with an instance. */
export abstract class IntegrationTarget {
  static fromFunction(fn: lambda.IFunctionRef): IntegrationTarget;
  static fromBotAlias(alias: lex.IBotAliasRef): IntegrationTarget;
  static fromCasesDomain(domain: cases.IDomainRef): IntegrationTarget;
  static fromAssistant(assistant: wisdom.IAssistantRef): IntegrationTarget;
  static fromArn(type: IntegrationType, arn: string): IntegrationTarget;

  /** The integration type the association is created with. */
  abstract readonly integrationType: IntegrationType;
  /** The ARN the association points at. */
  abstract readonly integrationArn: string;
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

**Attributes an import cannot supply stay off the interface.** `CfnInstance` also vends
`CreatedTime`, `InstanceStatus` and `ServiceRole`, and `CfnQueue` vends `Type`,
`LastModifiedTime` and `LastModifiedRegion`. An instance reached through `fromInstanceArn` has no way
to produce any of them, so they are properties of the `Instance` and `Queue` *classes* rather than
members of `IInstance` and `IQueue`. Putting them on the interface would force every import to either
lie or throw.

**The attribute surface is uneven, which is the main reason to state the interfaces explicitly.**
The attribute columns below were read from the generated L1s in 2.278.0. The `Ref` column is from the
CloudFormation Template Reference and has **not** been confirmed against a deployed stack:

| Resource | Attributes on the L1 | `Ref` per the docs |
| --- | --- | --- |
| `AWS::Connect::Instance` | `attrArn`, `attrId`, `attrCreatedTime`, `attrInstanceStatus`, `attrServiceRole` | instance id |
| `AWS::Connect::Queue` | `attrQueueArn`, `attrType`, `attrLastModifiedTime`, `attrLastModifiedRegion` | queue name |
| `AWS::Connect::ContactFlow` | `attrContactFlowArn` | flow name |

Queue having no id is absorbed by the L2 rather than passed to the customer. The `Instance` row is
also the one open question in this table: the generated `instanceRef` getter returns
`{ instanceArn: this.ref }` while the documentation says `Ref` yields the id, and the resource
separately vends `attrArn`. Either the documentation is stale or the reference carries an id in a
field named for an ARN. The registry schema's primary identifier is `Arn`, and codegen maps `Ref` to
the primary identifier, which favours the documentation being stale. The L2 sidesteps it by sourcing
`instanceArn` from `attrArn` and `instanceId` from `attrId`, which is correct under either reading.
**No defect is being filed until a stack that outputs `!Ref` for an instance and a queue has actually
been deployed.**

**Stateful resources.** `Instance` and `PhoneNumber` carry the `@stateful` annotation and a
`removalPolicy` prop *[awslint:state-annotation, awslint:state-removal-policy-prop]*. An instance
holds contact records, recordings and user configuration, and defaults to `RemovalPolicy.RETAIN`. A
phone number is a claimed external identifier that may not be reclaimable, and also defaults to
`RETAIN`. Every other construct in this module is annotated `@stateless`.

**Props take reference interfaces, and the L1s are inconsistent about it.** `QueueProps.instance` is
typed `IInstanceRef`, not `IInstance` and not `string` *[awslint:prefer-ref-interface]*. On its own
that is only consistency with the L1s that already accept a reference. Counted at 2.278.0, the 39
generated props interfaces split four ways, and the field is not even named consistently:

| How the instance is taken | Count | Resources |
| --- | --- | --- |
| `instanceArn: IInstanceRef \| string` | 12 | `ContactFlow`, `ContactFlowModule`, `EvaluationForm`, `HoursOfOperation`, `InstanceStorageConfig`, `Prompt`, `Queue`, `QuickConnect`, `RoutingProfile`, `SecurityProfile`, `UserHierarchyGroup`, `View` |
| `instanceId: IInstanceRef \| string` | 3 | `ApprovedOrigin`, `IntegrationAssociation`, `SecurityKey` |
| plain `string` | 18 | `instanceArn` on `AgentStatus`, `DataTable`, `DataTableAttribute`, `DataTableRecord`, `EmailAddress`, `Metric`, `Notification`, `PredefinedAttribute`, `Rule`, `TaskTemplate`, `TestCase`, `TrafficDistributionGroup`, `User`, `UserHierarchyStructure`, `Workspace`; `instanceId` on `DataLakeAssociation`, `UseCase`, `Vocabulary` |
| no instance field | 6 | `Instance`, the four `*Version` and `*Alias` types, and `PhoneNumber` |

That is 15 that accept a reference and 18 that do not. `PhoneNumber` is listed apart because its
`targetArn` is a plain string that takes an instance **or** a traffic distribution group ARN, so it
is an instance field only some of the time.

The three reference-typed `instanceId` fields are named for an id and documented as "the Amazon
Resource Name (ARN) of the instance", so their name and their content disagree. The three plain
`instanceId` fields are documented as "the identifier of the Amazon Connect instance", which does not
say which form it wants; the implementation has to settle each one against the resource handler. The
value the L2 adds here is uniformity: every construct in the module takes `instance: IInstanceRef`,
and resolves the ARN or the id from it per resource, so a customer never meets the mismatch.

**Enum-like classes where the service's value set is open.** `Permission`, `Channel` and
`IntegrationType` are enum-like classes with static members and an `of()` escape hatch; Connect
Customer adds values between CDK releases.

**Grants and metrics are Facades** exposed as readonly properties, not members of the resource
interfaces *[awslint:no-grants]*.

```ts
class InstanceGrants {
  static fromInstance(instance: IInstanceRef): InstanceGrants;
  /** Account-wide: `StartOutboundVoiceContact` supports no resource-level scoping. */
  startOutboundVoiceContact(grantee: iam.IGrantable): iam.Grant;
  startChatContact(grantee: iam.IGrantable, options?: ContactFlowGrantOptions): iam.Grant;
  startOutboundChatContact(grantee: iam.IGrantable, options?: ContactFlowGrantOptions): iam.Grant;
  startOutboundEmailContact(grantee: iam.IGrantable, options?: ContactFlowGrantOptions): iam.Grant;
  manageContactAttributes(grantee: iam.IGrantable): iam.Grant;
  describe(grantee: iam.IGrantable): iam.Grant;
}

interface ContactFlowGrantOptions {
  /**
   * The flows the grantee may start contacts in.
   * @default - every contact flow in the instance
   */
  readonly contactFlows?: IContactFlowRef[];
}
```

### How are features decomposed into building blocks?

Produced by the `mixin-analysis` procedure against the
[Mixins, Facades and Traits guidelines](https://github.com/aws/aws-cdk/blob/main/docs/MIXINS_DESIGN_GUIDELINES.md),
then recounted against 2.278.0. All **250** L1 properties across the 39 resources are accounted for:
18 owned by hand-written mixins, 27 tag properties, 191 pass-through, 5 required arrays, 5
channel-keyed arrays and 4 resource-constituting collections.

The count is 250 for the generated L1s that ship in 2.278.0, which were built from
`@aws-cdk/aws-service-spec` 0.1.234. The spec has since moved on: 0.1.240 lists **251**, because it
adds `PreEvaluationFilters` to `AWS::Connect::Rule`. That property is a nested object, not a
collection, so it lands in pass-through and changes no building block; it will appear in the first
`aws-cdk-lib` release built from the newer spec.

The dividing line is **typed input**, not merge behaviour. A property whose L2 shape is the L1 shape
goes through `CfnPropsMixin` in glue code, which is the exclusion the guidelines state: mixins are not
for a feature where "the implementation is primarily passing values through to the L1 resource." A
collection the L2 wants to express as construct references, `Duration`s or enum-like values earns a
hand-written mixin, which then also checks the duplicates its own reapplication can create.

| Feature | Building Block | Reasoning |
| --- | --- | --- |
| Queue quick connects | Mixin (hand-written) | Takes `IQuickConnectRef`, not ARN strings; synth-time duplicate check |
| Queue additional email addresses | Mixin (hand-written) | Takes `IEmailAddressRef`; maps to `EmailAddressProperty` |
| Routing profile queues | Mixin (hand-written) | Takes `IQueueRef`, `Channel` and `Duration`; duplicate queue/channel check |
| Routing profile manual assignment queues | Mixin (hand-written) | Takes `IQueueRef` and `Channel`; duplicate queue/channel check |
| Security profile permissions | Mixin (hand-written) | Takes the `Permission` enum-like class; de-duplicates |
| Security profile applications | Mixin (hand-written) | Takes `ApplicationType`; required-together namespace and permissions the L1 leaves optional |
| Security profile allowed flow modules | Mixin (hand-written) | Takes `IContactFlowModuleRef`, deriving the id the L1 wants |
| Security profile access control | Mixin (hand-written) | Four properties, one concept; takes `IUserHierarchyGroupRef`; rejects a hierarchy restriction with no group |
| User proficiencies | Mixin (hand-written) | Required-together value object; duplicate name/value check |
| Hours of operation hierarchy | Mixin (hand-written) | Takes `IHoursOfOperationRef`; two properties, one concept; rejects a link declared from both ends |
| Hours of operation overrides | Mixin (hand-written) | Typed `overrideType`, `Day`, `TimeOfDay` and recurrence; checks `effectiveFrom` is not after `effectiveTill` |
| Workspace associations | Mixin (hand-written) | Takes construct references rather than ARN strings |
| Email address aliases | Mixin (hand-written) | Takes `IEmailAddressRef` |
| Predefined attribute purposes | Mixin (hand-written) | Appends to an open-ended string collection the L2 does not otherwise surface |
| Grants, all resources | Facade | Serves an external consumer (the grantee) |
| Metrics, all resources | Facade | Serves an external consumer (the operator) |
| Notification recipients | **L2 prop, required** | A notification with no recipients is not a notification; changing `Recipients` replaces the resource |
| Instance feature toggles (14 `Attributes` members) | CfnPropsMixin | Property pass-through; mixins cannot change optionality or defaults, and `inboundCalls` / `outboundCalls` are required and defaulted |
| Per-channel configs (`phoneNumberConfigs`, `autoAcceptConfigs` and siblings) | L2 props, map-shaped | A map keyed by `Channel` makes per-channel uniqueness a type-level fact instead of a runtime check |
| Resource-constituting collections (`pages`, `media`, `fields`, `defaults`) | L2 props | Define the resource rather than extend it |
| Required arrays (`HoursOfOperation.config`, `User.securityProfileArns`, `EvaluationForm.items`, `View.actions`, `RoutingProfile.mediaConcurrencies`) | L2 props | Mixins cannot change optionality. `mediaConcurrencies` is both required and channel-keyed; it is counted here, not above |
| Tags, 27 properties | TagManager | Handled by CDK |
| 191 further properties, counting notification recipients | CfnPropsMixin | Pure pass-through |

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

**Three decisions depart from one mixin per L1 property**, and the Bar Raiser should push back if any
reads wrong. `SecurityProfileAccessControl` owns `allowedAccessControlTags`, `tagRestrictedResources`,
`hierarchyRestrictedResources` and `allowedAccessControlHierarchyGroupId`;
`HoursOfOperationHierarchy` owns `parentHoursOfOperations` and `childHoursOfOperations`; and
`HoursOfOperationOverrides` owns `hoursOfOperationOverrides` together with the typed override type
and recurrence. In each case the service documentation treats the group as one concept, and
splitting them would make a customer apply several objects to express one intent.

`GranularAccessControlConfiguration`, which carries data-table access permissions, is a
pass-through L2 prop rather than part of the access-control mixin: it is a nested object, not a
collection, and it concerns data-table rows rather than resource reachability.

**One collection is typed as primitives rather than construct references.**
`PredefinedAttributePurposes` takes strings, because the service publishes no value set for them.
Everything else — workspace associations, notification recipients, flow modules, hierarchy groups —
takes a reference interface, deriving the identifier the L1 wants inside `applyTo` with
`Fn.select(3, Fn.split('/', arn))` where the ARN does not split cleanly under
`ArnFormat.SLASH_RESOURCE_NAME`. That closes what an earlier draft of this RFC carried as an open
issue.

### Is this a breaking change?

No. New module, no existing API changed.

### What alternative solutions did you consider?

**One module for the whole Connect Customer family.** Rejected. CDK is one module per CloudFormation
namespace, and it would bloat the dependency for customers who use only core Connect Customer.

**One RFC for all four namespaces.** Rejected after drafting it. 71 resource types in one review is a
single point of blockage: a question about Customer Profiles stalls Connect Customer. Splitting costs
the unified integration model (see below) and buys independent review and release.

**A typed cross-module integration interface (`IConnectIntegrable`).** Rejected in favour of typed
factories on `IntegrationTarget`. An interface that the Cases, Customer Profiles and Wisdom modules
each implemented would couple this module to its siblings and force a review order on them, and
*[awslint:integrations-in-single-module]* would push the implementations into a fifth module. The
factories need none of that: they take the refs `aws-cdk-lib` already generates for every target,
so they live here, alongside the resource they create. An earlier draft took a bare ARN string
instead, to avoid the coupling; the generated refs give the type safety without it.

**Integration targets as one more value class, as RFC 1022 does for flow parameters.** Considered,
and `IntegrationTarget` is shaped like 1022's value classes on purpose: a factory per resource that
takes its generated ref, plus a string escape hatch. It stays a separate type because the two answer
different questions. A 1022 value says which resource an action uses, possibly resolved at contact
time; an integration target says which resource the instance trusts, which is always known at
synthesis.

**Props rather than mixins for the additive collections.** This is the decision the mixin analysis
turned on, and an earlier draft of this RFC got the reasoning wrong. That draft argued a prop cannot
append, because `combine()` replaces arrays. It can: `CfnPropsMixin` takes a `strategy`, and
`ArrayMergeStrategy.append()` has been available since well before this module was prototyped. The
argument that survives is narrower. A prop is a fine way to *set* a collection; it is a poor way to
accept `IQueueRef` plus `Channel` plus `Duration`, and it cannot be applied to an L1 at all. The
mixins exist for the typed surface, and the same feature then works on `CfnQueue` and `Queue` alike.

**Validating every documented service range.** An earlier draft of this RFC rejected out-of-range
priorities, delays and proficiency levels at construction, along with more than 50 overrides and
voice on manual assignment queues. Removed, following the rule RFC 1022 adopted for the same service
with its API Bar Raiser's agreement: those are the service's rules, it rejects violations at
deployment with the property named, and a copy here would drift from them. What remains is in
[What this module checks](#what-this-module-checks).

**Keeping the collections as props as well, delegating to the mixins.** Considered and not taken,
though it is the closest call in this RFC. `MIXINS_DESIGN_GUIDELINES.md` does say "mixins are not a
replacement for construct properties," and its *Refactoring L2 Properties into Mixins* section keeps
the property — but that section is explicitly about preserving backward compatibility when extracting
a property from a released L2, and this module has no released API. Shipping both spellings of
fourteen collections doubles the surface the Bar Raiser reviews and gives every customer two ways to
do one thing, with a merge question whenever they use both. The cost is discoverability, which is
drawback 3, and the README answers it by pointing at the Mixins section from the first example that
needs one. If the Bar Raiser prefers both spellings, adding the props later is additive; removing
them would not be.

**All 27 optional arrays as mixins.** Rejected, but not because a mixin is impossible. An earlier
draft claimed the per-channel arrays could not be mixins because appending a second entry for the
same channel produces an invalid resource; `ArrayMergeStrategy.replaceByKey('channel')` merges them
correctly. They are props because the channel set is small and closed, so a map keyed by `Channel`
makes uniqueness a *type-level* fact rather than something a merge strategy has to get right. The
resource-constituting collections stay props because the resource is not valid without them, and a
mixin cannot change optionality.

**Contact flow authoring in this module.** Rejected, and now moot:
[RFC 1022](https://github.com/aws/aws-cdk-rfcs/pull/1025) proposes
`@aws-cdk/aws-connect-flow-builder-alpha` for flow content and explicitly defers the `ContactFlow`
and `ContactFlowModule` resource L2s to this module. The two meet in two places, and neither creates
a dependency between them: the `content` string, and the generated `I*Ref` interfaces that 1022's
value classes are built from and this module's L2s implement. The two designs were made consistent
on purpose, so that a resource created here is the natural argument to every flow action that uses
it.

### What are the drawbacks of this solution?

1. **39 constructs and 14 mixins** is a large surface to review in one pass.
2. **The design depends on decisions in another RFC.** The value classes this module's L2s feed,
   and the opt-in integration Mixin that will call `addIntegration`, belong to RFC 1022. A rename
   there is a README change here, and a change to how the Mixin associates functions is a change to
   what `addIntegration` must keep safe to repeat.
3. **Mixins are a newer pattern and the discoverability is worse than props.** A customer reading
   `RoutingProfileProps` will not find `queues` there and has to know to look for a mixin. The README
   points at the Mixins section from the routing profile example for exactly this reason, and the
   alternatives section above explains why both spellings are not shipped.
4. **The module lags the service.** New resource types need a CDK release; the escape hatch is the L1.
5. **Splitting the RFCs means no single document shows the whole Connect Customer family.** The
   integration model is described here and referenced from the siblings.
6. **Attaching a phone number to a flow is still imperative.** CloudFormation models no such
   property, so the L2 cannot express it without a custom resource. Open issue 9.
7. **Fewer checks than a customer might expect.** Out-of-range values now reach CloudFormation and
   fail there, which is a slower loop than a synthesis error. This is the trade RFC 1022 made for the
   same reason: the service's message names the property, and a stale copy of its rules would be
   worse than none.
8. **Console edits and the CDK app can disagree.** See
   [Ownership and drift](#ownership-and-drift). The module cannot prevent it; it can only say which
   side owns what.

### What is the high-level project plan?

Dates are anchored to **T0 = this RFC is merged**, not to a calendar, because an earlier draft of
this plan expressed its schedule in absolute dates and silently expired.

| Phase | Work | Duration |
| --- | --- | --- |
| **1** | `Instance`, `Queue`, `RoutingProfile`, `HoursOfOperation`, `ContactFlow`, `ContactFlowVersion`, `ContactFlowModule`, `ContactFlowModuleVersion`, `ContactFlowModuleAlias`, `PhoneNumber`, `User`, `SecurityProfile`, `QuickConnect`, `IntegrationAssociation` with `addIntegration`, and the 11 mixins over those resources | 5 weeks |
| **2** | `Rule`, `AgentStatus`, `Prompt`, `EvaluationForm`, `TaskTemplate`, `View` + `ViewVersion`, `PredefinedAttribute`, `Vocabulary`, `TestCase`, `Metric`, and `PredefinedAttributePurposes` | 3 weeks |
| **3** | `UseCase`, `DataLakeAssociation`, `InstanceStorageConfig`, `SecurityKey`, `ApprovedOrigin`, `UserHierarchyGroup`, `UserHierarchyStructure`, `TrafficDistributionGroup` | 3 weeks |
| **4** | `DataTable` + `DataTableAttribute` + `DataTableRecord`, `EmailAddress`, `Notification`, `Workspace`, and their 2 mixins | 2 weeks |

Each phase lands as its own pull request with unit tests, integration tests and README sections, so
review is incremental rather than one 39-resource drop. `IntegrationAssociation` is in Phase 1, not
Phase 3 as an earlier draft had it, because RFC 1022's opt-in integration Mixin calls
`addIntegration` and should not wait on it.

**Leaving alpha.** Stabilizing needs more than the resources existing. The module asks to leave
alpha when all of the following hold:

- every resource type in Phase 1 has an L2 and every mixin over those resources exists, so a working
  contact centre can be defined without L1s;
- each L2 and mixin has unit tests, and each feature area has an integration test deployed to a real
  instance, including the deploy tests in open issue 6;
- the open issues that change public API (1, 3, 8 and 10) are decided;
- the module has been used for at least one alpha release cycle by a team outside the authors, and
  its feedback is answered.

**A joint milestone with RFC 1022.** The flow builder produces content for `ContactFlow` and
`ContactFlowModule`, and its opt-in Mixin associates functions through `addIntegration`, so 1022's
own stabilization depends on Phase 1 of this module. This RFC proposes a shared milestone: Phase 1
here and the flow builder alpha are released together, and the two modules ask to leave alpha
together, once the criteria above hold and 1022's own are met. The proposal still needs the flow
builder team's agreement.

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
4. **`DataTableRecord` models data, not infrastructure.** Managing individual records through stack
   lifecycle has surprising deletion semantics. It may be better left L1-only.
5. **EventBridge helpers.** Connect Customer publishes contact and agent events;
   `onContactConnected()` style helpers are not in this RFC. `@aws-cdk/mixins-preview` already carries
   a generated Connect Customer events mixin, so the question is whether this module surfaces it.
6. **Two deploy tests before implementation.** First, `Ref` on `AWS::Connect::Instance` and
   `AWS::Connect::Queue`: deploy a stack that outputs `!Ref` for both before deciding whether the
   documentation or the generated reference is wrong, and file upstream against whichever it turns
   out to be. The L2 is correct either way. Second, drift: add an hours of operation override in the
   admin website, change an unrelated property of the same resource in code, deploy, and record
   whether the console override survives. The answer decides how strongly
   [Ownership and drift](#ownership-and-drift) has to warn, and the same test is worth running for
   each mixin-owned collection.
7. **`GranularAccessControlConfiguration` is a pass-through prop today.** Once data tables have an L2,
   its `dataTableAccessControlConfiguration` should probably take `IDataTableRef` rather than a name,
   which would make it a mixin on the same footing as the other access controls.
8. **How many of the 264 security profile permissions to ship as static members.** Two bare strings
   plus 262 of the form `Resource.Action` over 104 resources and 39 actions. A flat class with all 264
   gives autocomplete the whole set but cannot be maintained by hand, and the list exists only as
   documentation — there is no API to generate it from. A composed form
   (`Permission.of('Queues', Action.VIEW)`) is small but lets a customer name a pair the service
   rejects, because the actions are not uniform across resources: `Queues` has `EnableAndDisable`,
   `AccessMetrics` has `RealTimeMetrics`, and most resources have neither. The proposal is roughly 30
   static members for the commonly used permissions plus an unchecked `of()`, accepting that
   the long tail is reached by string. Worth deciding with the API Bar Raiser before
   `SecurityProfile` is written.
9. **A custom resource for `AssociatePhoneNumberContactFlow`.** `AWS::Connect::PhoneNumber` claims a
   number and targets an instance or a traffic distribution group, but attaching it to a contact
   flow is API-only. A custom resource would make the common case declarative at the cost of a
   Lambda in every stack that uses it.
10. **`startOutboundVoiceContact` is account-wide.** The Service Authorization Reference lists no
    resource type and no condition key for `connect:StartOutboundVoiceContact`, so the grant has to
    emit `Resource: "*"`, and a Lambda granted it on one instance can place calls through every
    instance in the account. If the action gains resource-level support, the grant narrows to the
    instance with no API change. Until then the Bar Raiser should decide whether an account-wide
    grant belongs on `InstanceGrants` at all, or on a separate account-level surface whose name does
    not imply an instance scope.

## Appendix

### A. Prototype status

The counts, property names and types in this RFC come from `aws-cdk-lib` 2.278.0. **The prototype
does not: it was written against an `aws/aws-cdk` checkout pinned to `730b2eec` (2026-08-31), the
commit `@aws-cdk/aws-connect-flow-builder-alpha` was developed against.** Re-pinning it is the first
implementation task, and the delta is known: `Attributes` gained `AutoMuteAgentOnHold`, so the
feature-toggle props go from thirteen to fourteen, and `CfnUseCase` and `CfnVocabulary` now exist.

**Built so far:** the package scaffold, module configuration, and the `Instance` construct with
`IInstance`, `InstanceBase`, `IdentityManagementType`, the feature-toggle props, validation of the
`EXISTING_DIRECTORY` / `CONNECT_MANAGED`-`SAML` split, and `RETAIN` by default. That validation predates the
checking rules in [What this module checks](#what-this-module-checks): which identity types need a
directory is the service's rule, so re-pinning the prototype also removes it. `tsc --noEmit` is
clean on that one construct at the pinned commit.

**Not built:** the other 38 constructs, all 14 mixins, the grants and metrics Facades, unit tests,
README rosetta examples and integration tests. `awslint` and `jsii` have not been run against the
module at all, so none of the awslint rules cited in this RFC have been machine-checked — they are
read from `DESIGN_GUIDELINES.md` and applied by hand. The mixin interfaces in Appendix D are proposed
shapes, not compiled code. No stack from this module has been deployed, which is why open issue 6
exists.

Writing the one construct against the generated code rather than the documentation did pay for
itself: at the pinned commit `AttributesProperty` had thirteen members where the CloudFormation
documentation listed fourteen, which looked like a documentation error and was in fact codegen
lagging the spec by one release. Reading generated code is necessary but not sufficient — a
generated artifact has its own publication date, and this RFC now states which one.

### B. CloudFormation resource coverage

Read from the generated L1s in `aws-cdk-lib` 2.278.0 on 2026-12-07.

| Namespace | Resource types | Generated L1s | Covered here |
| --- | --- | --- | --- |
| `AWS::Connect` | 39 | 39 | **39**, including `ContactFlow` and `ContactFlowModule`, which RFC 1022 defers here |
| `AWS::Cases` | 7 | 7 | its own RFC |
| `AWS::CustomerProfiles` | 11 | 11 | its own RFC |
| `AWS::Wisdom` | 14 | 14 | its own RFC |

Every namespace in the family is complete at 2.278.0. `UseCase` and `Vocabulary` had no generated L1
as recently as the prototype's pinned commit and now do, which is why this module covers 39 rather
than the 37 an earlier draft claimed. An earlier draft also reported gaps in the sibling namespaces;
those counts came from an older checkout and were wrong for this release. `AWS::Cases::RelatedItem`,
`AWS::CustomerProfiles::RecommenderFilter`, `RecommenderSchema`, and `AWS::Wisdom::Content` and
`ContentAssociation` all have generated L1s.

The lesson for the sibling RFCs is to name the release they counted, because the gap closes between
releases. The module names are `aws-cases`, `aws-customerprofiles` and `aws-wisdom`; codegen spells
the Cases namespace `AWS::Cases`, and every generated Cases L1 links to an `aws-resource-cases-*`
documentation anchor.

### C. Integration model reference

| Target | CloudFormation mechanism | This module |
| --- | --- | --- |
| Cases domain | `AWS::Connect::IntegrationAssociation`, type `CASES_DOMAIN` | `addIntegration(IntegrationTarget.fromCasesDomain(...))` |
| Wisdom assistant | `AWS::Connect::IntegrationAssociation`, type `WISDOM_ASSISTANT` | `addIntegration(IntegrationTarget.fromAssistant(...))` |
| Lex bot | `AWS::Connect::IntegrationAssociation`, type `LEX_BOT` | `addIntegration(IntegrationTarget.fromBotAlias(...))` |
| Lambda function | `AWS::Connect::IntegrationAssociation`, type `LAMBDA_FUNCTION`, plus a Lambda permission | `addIntegration(IntegrationTarget.fromFunction(...))`, or RFC 1022's opt-in Mixin |
| Customer Profiles domain | `AWS::CustomerProfiles::Integration`, `Uri` = instance ARN | the Customer Profiles module, from its own side |
| Phone number to contact flow | none — `AssociatePhoneNumberContactFlow` API only | open issue 9 |

Customer Profiles is the exception among the declarative ones: its association is a
`AWS::CustomerProfiles` resource, so it is created from that module rather than this one. That
asymmetry is CloudFormation's. `addIntegration` has no Customer Profiles factory for that reason:
the association is not an `AWS::Connect` resource, so it is not this module's to create.

### D. Proposed Mixin Interfaces

Shapes only — none of this is compiled yet. `Mixin` is the abstract base from `aws-cdk-lib`. Every
mixin below maps its typed input to the CFN shape and then writes it through `CfnPropsMixin` with
`PropertyMergeStrategy.combine({ arrays: ArrayMergeStrategy.append() })`, so applying one twice adds
rather than replaces. Each also rejects an empty collection at construction, and each whose
collection has a uniqueness rule registers a `node.addValidation()` duplicate check.

Eight files under `lib/mixins/`, each named after its resource, exported as
`export * as mixins from './mixins'`: `queue.ts` (2), `routing-profile.ts` (2),
`security-profile.ts` (4), `user.ts` (1), `hours-of-operation.ts` (2), `workspace.ts` (1),
`email-address.ts` (1), `predefined-attribute.ts` (1).

#### Queue

```ts
/**
 * Adds quick connects to a queue.
 *
 * Appends to the quick connects already configured rather than replacing them.
 * Applying this mixin twice with the same quick connect fails at synthesis.
 */
export class QueueQuickConnects extends Mixin {
  public constructor(quickConnects: IQuickConnectRef[]);
  // supports(): CfnQueue — appends to quickConnectArns
}

/** Adds email addresses to a queue, beyond the one in its outbound email configuration. */
export class QueueAdditionalEmailAddresses extends Mixin {
  public constructor(emailAddresses: IEmailAddressRef[]);
  // supports(): CfnQueue — appends { emailAddressArn } to additionalEmailAddresses
}
```

Both take reference interfaces rather than ARN strings *[awslint:props-no-arn-refs]*, and the CFN type
`EmailAddressProperty` is mapped inside `applyTo` so it never appears in the signature
*[awslint:props-no-cfn-types]*. "Additional" is kept against the "Concise" guideline because the word
is load-bearing: these are additional to the outbound-config address, which is the service's own term.

**Validation.** Constructor-time: reject an empty array. Synth-time: reject a quick connect or email
address added twice.

#### RoutingProfile

```ts
/** Adds queues to a routing profile. Appends rather than replaces. */
export class RoutingProfileQueues extends Mixin {
  public constructor(queues: RoutingProfileQueue[]);
  // supports(): CfnRoutingProfile — appends to queueConfigs
}

/** A queue in a routing profile, with the channel it serves and its routing order. */
export interface RoutingProfileQueue {
  /** The queue to route contacts from. Maps to `queueReference.queueArn`. */
  readonly queue: IQueueRef;
  /** The channel this entry applies to. Maps to `queueReference.channel`. */
  readonly channel: Channel;
  /** The order contacts from this queue are handled in, 1 to 99. Lower is higher priority. */
  readonly priority: number;
  /** How long a contact waits in this queue before routing. 0 to 9999 seconds. */
  readonly delay: Duration;
}

/** Adds manual assignment queues to a routing profile. Tasks, emails and chats only. */
export class RoutingProfileManualAssignmentQueues extends Mixin {
  public constructor(queues: RoutingProfileManualAssignmentQueue[]);
  // supports(): CfnRoutingProfile — appends to manualAssignmentQueueConfigs
}
```

`RoutingProfileQueue` is a required-together value object rather than four flattened props. That is
the exception `DESIGN_GUIDELINES.md` "Flat" carves out — *"if flattening the properties would force
you to add construction-time validation that throws when some — but not all — of them are set, group
them into a required-together object instead"* — and it is the same shape as the Glue
`workerConfiguration` example in that section. The L1's own `queueReference` nesting, which only
groups, is flattened away into `queue` and `channel`. `delay` is a `Duration`, so no unit suffix is
needed in the name.

**Validation.** Constructor-time: reject an empty array. Synth-time: reject a repeated queue/channel
pair. `priority` and `delay` are documented above with the service's ranges and not checked.

#### SecurityProfile

```ts
/** Adds permissions to a security profile. Repeated permissions are de-duplicated. */
export class SecurityProfilePermissions extends Mixin {
  public constructor(permissions: Permission[]);
  // supports(): CfnSecurityProfile — appends to permissions
}

/** Gives a security profile access to third-party applications and MCP servers. */
export class SecurityProfileApplications extends Mixin {
  public constructor(applications: SecurityProfileApplication[]);
  // supports(): CfnSecurityProfile — appends to applications
}

/** The kind of application a security profile grants access to. */
export class ApplicationType {
  /** A third-party application, which supports only the `ACCESS` permission. */
  public static readonly THIRD_PARTY_APPLICATION: ApplicationType;
  /** An MCP server, whose permissions are tool identifiers. */
  public static readonly MCP: ApplicationType;
  /** Any value the service accepts that this release does not name. */
  public static of(value: string): ApplicationType;
}

export interface SecurityProfileApplication {
  /** Namespace of the application. */
  readonly namespace: string;
  /**
   * Permissions the agent is granted on the application. Third-party
   * applications support only `ACCESS`; MCP servers take tool identifiers.
   */
  readonly applicationPermissions: string[];
  /**
   * The kind of application.
   * @default - the service default
   */
  readonly applicationType?: ApplicationType;
}

/** Links flow modules to a security profile. */
export class SecurityProfileAllowedFlowModules extends Mixin {
  public constructor(flowModules: SecurityProfileFlowModule[]);
  // supports(): CfnSecurityProfile — appends to allowedFlowModules
}

export interface SecurityProfileFlowModule {
  /** The flow module. Its id is derived from the reference's ARN. */
  readonly flowModule: IContactFlowModuleRef;
  /**
   * The kind of flow module.
   * @default - the service default
   */
  readonly flowModuleType?: string;
}

/** Restricts a security profile's access by tag or by agent hierarchy. */
export class SecurityProfileAccessControl extends Mixin {
  public constructor(props: SecurityProfileAccessControlProps);
  // supports(): CfnSecurityProfile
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
   * The hierarchy group the profile's access is limited to. Required when
   * `hierarchyRestrictedResources` is set. Maps to
   * `allowedAccessControlHierarchyGroupId`.
   * @default - no hierarchy restriction
   */
  readonly hierarchyGroup?: IUserHierarchyGroupRef;
  /**
   * Resources the profile applies hierarchy restrictions to. `User` is the only
   * resource name Connect Customer currently accepts.
   * @default - no resources are hierarchy-restricted
   */
  readonly hierarchyRestrictedResources?: string[];
}
```

`permissions` takes the `Permission` enum-like class because the service maintains a 264-value list
that grows between CDK releases. `allowedAccessControlTags` takes a map so `cdk.CfnTag` stays out of
the public signature. `applicationPermissions` keeps the L1's own property name, and the mixin makes
it and `namespace` required even though the L1 leaves both optional: an application entry with
neither configures nothing.

**Validation.** Constructor-time: reject empty collections; for `SecurityProfileAccessControl`, reject
all four props being absent, and reject `hierarchyRestrictedResources` without `hierarchyGroup` and
vice versa. Apply-time: reject a second `hierarchyGroup`, which is a single value and would otherwise
silently replace the first. Repeated permissions are de-duplicated.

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
  /** The level of the proficiency, 1 to 5. */
  readonly level: number;
}
```

Required-together value object, same Flat exception as `RoutingProfileQueue`.

**Validation.** Constructor-time: reject an empty array. Synth-time: reject a repeated name/value
pair. `level` is documented with the service's range and not checked.

#### HoursOfOperation

```ts
/** Links an hours of operation into a hierarchy of parents and children. */
export class HoursOfOperationHierarchy extends Mixin {
  public constructor(props: HoursOfOperationHierarchyProps);
  // supports(): CfnHoursOfOperation
  // appends to parentHoursOfOperations and childHoursOfOperations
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

/**
 * How often a recurring override repeats.
 *
 * A plain enum: the CloudFormation schema lists `WEEKLY | MONTHLY | YEARLY` as
 * the allowed values, so the set is closed.
 */
export enum RecurrenceFrequency {
  /** Repeat every week, on the weekdays named in `config`. */
  WEEKLY = 'WEEKLY',
  /** Repeat every month, pairing with `byMonthDay` or `byWeekdayOccurrence`. */
  MONTHLY = 'MONTHLY',
  /** Repeat every year, pairing with `byMonth`. */
  YEARLY = 'YEARLY',
}

/**
 * How an override changes the schedule for the dates it covers.
 *
 * A plain enum: the CloudFormation schema lists `STANDARD | OPEN | CLOSED` as
 * the allowed values, so the set is closed.
 */
export enum HoursOfOperationOverrideType {
  /**
   * Temporary hours: a one-off override for dates whose hours supersede
   * every other setting for that date range.
   */
  STANDARD = 'STANDARD',
  /** A recurring event during which operations are open. */
  OPEN = 'OPEN',
  /**
   * A recurring event during which operations are closed. A range from
   * `00:00` to `00:00` covers the entire day.
   */
  CLOSED = 'CLOSED',
}

export interface HoursOfOperationOverride {
  readonly overrideName: string;
  /**
   * How the override changes the schedule.
   * @default HoursOfOperationOverrideType.STANDARD
   */
  readonly overrideType?: HoursOfOperationOverrideType;
  /** First date the override applies, as `YYYY-MM-DD`. */
  readonly effectiveFrom: string;
  /** Last date the override applies, as `YYYY-MM-DD`. */
  readonly effectiveTill: string;
  /**
   * The ranges the override applies to, per weekday. Required because the
   * L1's `overrideConfig` is.
   */
  readonly config: HoursOfOperationOverrideConfig[];
  /**
   * The pattern a recurring event repeats on, for `OPEN` and `CLOSED`.
   * @default - no recurrence
   */
  readonly recurrence?: HoursOfOperationRecurrence;
  /** @default - no description */
  readonly description?: string;
}

/**
 * The days and times an override covers.
 *
 * The same three fields as `HoursOfOperationProps.config`, but a distinct CFN
 * type: the override uses `OverrideTimeSliceProperty` where the schedule uses
 * `HoursOfOperationTimeSliceProperty`. `TimeOfDay` maps to both.
 */
export interface HoursOfOperationOverrideConfig {
  readonly day: Day;
  readonly startTime: TimeOfDay;
  readonly endTime: TimeOfDay;
}

/**
 * Repeats an override on a schedule. Maps to the L1's `recurrenceConfig`,
 * whose single `recurrencePattern` member this flattens away.
 */
export interface HoursOfOperationRecurrence {
  /**
   * How often the override repeats.
   * @default - the service default
   */
  readonly frequency?: RecurrenceFrequency;
  /**
   * Repeat every nth occurrence of `frequency`.
   * @default - the service default
   */
  readonly interval?: number;
  /**
   * Month the event occurs in, 1 to 12. Used with a yearly frequency. The
   * service accepts only one value.
   * @default - every month
   */
  readonly byMonth?: number[];
  /**
   * Day of the month the event occurs on, 1 to 31, or -1 for the last day.
   * Used with a monthly or yearly frequency, and not together with
   * `byWeekdayOccurrence`.
   * @default - derived from the date range
   */
  readonly byMonthDay?: number[];
  /**
   * Which occurrence of a weekday within the month the event falls on. Not
   * used together with `byMonthDay`.
   * @default - derived from the date range
   */
  readonly byWeekdayOccurrence?: number[];
}
```

**Validation.** Constructor-time: reject an empty overrides collection, and an override whose
`effectiveFrom` is after its `effectiveTill`. Synth-time, on the hierarchy mixin: reject a link
declared from both ends. Nothing else is checked: override type and recurrence combinations, the
recurrence field ranges and the number of overrides are the service's rules, and it rejects
violations when the resource is created.

#### Single-collection mixins

```ts
/** Associates resources with an agent workspace. */
export class WorkspaceAssociations extends Mixin {
  /** @param associations the resources to surface in the workspace. */
  public constructor(associations: cdk.IResource[]);
  // supports(): CfnWorkspace — appends ARNs to associations
}

/** Adds alias addresses that deliver to one email address resource. */
export class EmailAddressAliases extends Mixin {
  public constructor(aliases: IEmailAddressRef[]);
  // supports(): CfnEmailAddress — appends to aliasConfigurations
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

`Notification.recipients` has no mixin: it was one in an earlier draft of this RFC, and changing
`Recipients` replaces the notification rather than updating it, so recipients are part of what the
resource is. They are a required `NotificationProps.recipients` instead.

**Validation.** All three: reject an empty array at construction, and an entry added twice. No other
validation.
