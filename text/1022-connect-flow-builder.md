# Amazon Connect Flow Builder

* **Original Author(s):**: @prettyp-amazon
* **Tracking Issue**: #1022
* **API Bar Raiser**: @otaviomacedo

Amazon Connect Customer contact flows and flow modules are defined by a JSON document in the Connect Customer flow
language, which CDK users today must hand-write or export from the flow designer and pass to `CfnContactFlow` /
`CfnContactFlowModule` as an opaque string. This RFC proposes `@aws-cdk/aws-connect-flow-builder-alpha`, a
library that builds that document from typed, composable action constructs.

## Working Backwards

### README

*The sections below are the core of the module README. The README's remaining sections, one per use case, follow
the same patterns.*

#### Amazon Connect Customer Flow Builder Construct Library

This library builds the content of Amazon Connect Customer [contact flows and flow
modules](https://docs.aws.amazon.com/connect/latest/adminguide/connect-contact-flows.html). A flow's behaviour
is described by a document in the Connect Customer
[flow language](https://docs.aws.amazon.com/connect/latest/devguide/flow-language-actions.html). You build that
document out of action constructs, and pass the result to the `content` of a `CfnContactFlow` or
`CfnContactFlowModule` from `aws-cdk-lib/aws-connect`.

```ts
import * as connect from 'aws-cdk-lib/aws-connect';
import * as connectflows from '@aws-cdk/aws-connect-flow-builder-alpha';
```

#### Contact flows

A contact flow defines how a contact is handled: the prompts the customer hears, the branching logic, and where
the contact is routed. Wire actions together, then render the graph starting from the first action with
`FlowContent.forFlow`:

```ts
declare const instance: connect.CfnInstance;

const end = new connectflows.DisconnectParticipant(this, 'End');

const greeting = new connectflows.MessageParticipant(this, 'Greeting', {
  message: connectflows.Message.text(connectflows.ParameterValue.fromString('Thanks for calling.')),
});
greeting.next(end);

new connect.CfnContactFlow(this, 'InboundFlow', {
  instanceArn: instance.attrArn,
  name: 'inbound',
  type: 'CONTACT_FLOW',
  content: connectflows.FlowContent.forFlow(greeting).render(),
});
```

`render` returns the flow language document as a string. It is resolved at synthesis, so transitions you add
after creating the `CfnContactFlow` are still included. The flow's name, type, state, description and tags are
set on `CfnContactFlow` as usual.

A flow you already have as flow language, for example one exported from the flow designer, needs no builder:
pass the JSON string to `content` directly.

#### Viewing and editing a deployed flow

A flow deployed this way can be opened in the flow designer. The library doesn't write the designer's layout
metadata, so the blocks may open on top of each other; use the designer's **Auto arrange** button to lay them out.

The CDK app owns the flow. An edit saved in the flow designer is overwritten, without warning, the next time the
stack is deployed, so make changes in code.

#### Flow modules

A flow module is a reusable piece of flow logic that contact flows invoke with `InvokeFlowModule`. Its content
is built the same way, starting with `FlowContent.forModule`:

```ts
declare const instance: connect.CfnInstance;
declare const start: connectflows.NonTerminalAction;

new connect.CfnContactFlowModule(this, 'AuthModule', {
  instanceArn: instance.attrArn,
  name: 'authenticate-caller',
  content: connectflows.FlowContent.forModule(start).render(),
});
```

Connect Customer requires a module's content to declare the interface it presents to the flows that invoke it,
and rejects that declaration in a contact flow. `forModule` adds it for you: a module built this way exposes
the two branches the flow designer gives a module by default, `Success` and `Error`, and takes no inputs.
Declaring custom inputs, outputs and branches is not supported
yet.

#### Actions

An action is one step in a flow. Each action in the flow language has a construct of the same name, and the flow
is the graph you build by wiring them together. You pass only the first action to `FlowContent`; the rest are
collected by following the transitions out of it. Identifiers, `NextAction` references and the flat `Actions`
array are generated.

There are two kinds of action. A *terminal* action, such as `DisconnectParticipant` or `EndFlowExecution`, ends the
flow and has no transitions. Every other action continues the flow and needs a default transition, set with
`next`:

```ts
const end = new connectflows.DisconnectParticipant(this, 'End');

const message = new connectflows.MessageParticipant(this, 'Message', {
  message: connectflows.Message.text(connectflows.ParameterValue.fromString('Please hold.')),
});
message.next(end);
```

An action's identifier is its name in the flow language and in Connect Customer's flow logs. By default it is the
construct id, so it stays the same when the construct moves to another scope; characters Connect Customer doesn't
accept in an identifier are dropped. Two actions in one flow with the same construct id fail at synthesis, and one
of them needs an `identifier`. Set `identifier` too for a name of your own, for example one carried over from a
flow built in the flow designer, or for an action you refer to in log queries or alarms:

```ts
new connectflows.MessageParticipant(this, 'Greeting', {
  identifier: 'Greeting-Main',
  message: connectflows.Message.text(connectflows.ParameterValue.fromString('Thanks for calling.')),
});
```

#### Handling errors

`addErrorTransition` routes the flow somewhere else when an action fails. Use `ActionErrorType.NO_MATCHING_ERROR`
to catch any error that has no more specific handler:

```ts
declare const end: connectflows.DisconnectParticipant;
declare const apology: connectflows.MessageParticipant;

const greeting = new connectflows.MessageParticipant(this, 'Greeting', {
  message: connectflows.Message.text(connectflows.ParameterValue.fromString('Thanks for calling.')),
});
greeting.next(end);
greeting.addErrorTransition(connectflows.ActionErrorType.NO_MATCHING_ERROR, apology);
```

Connect Customer requires some actions to route particular errors, and rejects the whole flow if one is missing. For
example, a `GetParticipantInput` that branches on input must route `NO_MATCHING_ERROR`, `NO_MATCHING_CONDITION`
and `INPUT_TIME_LIMIT_EXCEEDED`. A required error you don't route yourself goes to `next`, as it does in the flow
designer, so a simple flow needs no error handling to deploy.

#### Static and dynamic values

Most action parameters take a `ParameterValue`, the equivalent of the flow designer's *Set manually* and *Set
dynamically* options. `fromString` and `fromNumber` build literal values, and `fromJsonPath` builds a reference
that Connect Customer resolves while the contact is in the flow:

```ts
declare const end: connectflows.DisconnectParticipant;

const greeting = new connectflows.MessageParticipant(this, 'Greeting', {
  message: connectflows.Message.text(connectflows.ParameterValue.fromString('Hello $.Attributes.firstName, welcome back.')),
});
greeting.next(end);
```

A reference can point at anything the flow language exposes: `$.Attributes.<name>` for a contact attribute,
`$.FlowAttributes.<name>` for a flow attribute, `$.External.<key>` for a Lambda function's result,
`$.ContactId`, `$.Metrics.Queue.<metric>` for queue metrics, and so on. A literal string can also embed
references, as the greeting above does.

`fromJsonPath` throws if the path doesn't start with `$.`. Without that check, the value would be sent as literal
text, which Connect Customer accepts, and the flow would deploy cleanly but read the wrong value at runtime.

Parameters that Connect Customer requires to be fixed take a plain `string`, `number` or enum instead of
a `ParameterValue`, so passing a reference there is a compile error.

Time limits, delays and timeouts take a `DurationValue` the same way: a fixed
`Duration`, or a reference to a number resolved at contact time. A reference
names the unit it holds:

```ts
declare const end: connectflows.DisconnectParticipant;

const details = new connectflows.ShowView(this, 'TakeDetails', {
  viewId: connectflows.ParameterValue.fromString('DetailView'),
  invocationTimeLimit: connectflows.DurationValue.secondsFromJsonPath('$.Attributes.viewTimeoutSeconds'),
});
details.next(end);
```

Synthesis fails if the unit isn't the one the parameter reads, which each
parameter's documentation gives. Connect Customer accepts a reference for some of
these parameters and rejects it for others, at deployment.

#### Branching

Actions that branch have a method for each kind of branch, named after what it matches: `Compare.when`,
`GetParticipantInput.whenDtmf`, `ConnectParticipantWithLexBot.whenIntent`, and so on. When no branch matches, the
flow follows `next`:

```ts
declare const end: connectflows.DisconnectParticipant;
declare const goldQueue: connectflows.MessageParticipant;

const branch = new connectflows.Compare(this, 'CheckTier', {
  comparisonValue: connectflows.ParameterValue.fromJsonPath('$.Attributes.tier'),
});
branch.when(connectflows.Condition.isEqualTo('gold'), goldQueue);
branch.next(end);
```

A `Compare` can also test several values at once. Give each condition the
value it tests as a second argument, combine them with `Condition.and` or
`Condition.or`, and leave out `comparisonValue`:

```ts
declare const end: connectflows.DisconnectParticipant;
declare const priority: connectflows.MessageParticipant;

const tier = connectflows.ParameterValue.fromJsonPath('$.Attributes.tier');
const age = connectflows.ParameterValue.fromJsonPath('$.Attributes.age');

const check = new connectflows.Compare(this, 'CheckCustomer');
check.when(connectflows.Condition.and(
  connectflows.Condition.isEqualTo('gold', tier),
  connectflows.Condition.numberGreaterThan(18, age),
), priority);
check.next(end);
```

To test whether a value is set, or whether a map has a key, use
`Condition.exists` and `Condition.keyExists`. Combined with `and` or `or`, each
names the value it tests; on their own, they test `comparisonValue`:

```ts
declare const end: connectflows.DisconnectParticipant;
declare const member: connectflows.MessageParticipant;

const check = new connectflows.Compare(this, 'CheckMember');
check.when(connectflows.Condition.and(
  connectflows.Condition.exists(connectflows.ParameterValue.fromJsonPath('$.Attributes.loyaltyId')),
  connectflows.Condition.keyExists('vip', connectflows.ParameterValue.fromJsonPath('$.Attributes.preferences')),
), member);
check.next(end);
```

Connect Customer supports combined conditions only on instances where enhanced
compare conditions are enabled, and rejects the flow at deployment elsewhere.
Each `and` or `or` takes between 2 and 10 conditions, which cannot themselves be
combined, and a `Compare` takes up to 10 of them. A `Compare` uses either simple
or combined conditions, not both, and synthesis fails if they are mixed.

Some actions are only valid with every branch routed. For example, a `Loop` needs both `whenLooping` and
`whenDoneLooping`. If one is missing, synthesis fails with an error naming the method to call.

#### Actions by area

The library has a construct for each of the 82 flow-language actions. Each takes the parameters of its action in
the [flow language reference](https://docs.aws.amazon.com/connect/latest/devguide/flow-language-actions.html),
with the same names in camelCase.

| Area | Actions |
| --- | --- |
| Flow control and branching | `Compare`, `CheckHoursOfOperation`, `DistributeByPercentage`, `Loop`, `Wait`, `EvaluateDataTableValues`, `ListDataTableValues`, `UpsertDataTableValues` |
| Messages and input | `MessageParticipant`, `MessageParticipantIteratively`, `GetParticipantInput`, `ShowView`, `RenderMessageTemplate`, `LoadContactContent`, `StartExistingMessageProcessing` |
| Bots and AI | `ConnectParticipantWithLexBot`, `ConnectParticipantWithAgenticCx`, `CreateWisdomSession`, `InvokeExternalTool`, `LoadExternalToolResult` |
| Routing and queues | `TransferContactToQueue`, `TransferContactToAgent`, `DequeueContactAndTransferToQueue`, `OfferContactToAgent`, `UpdateContactTargetQueue`, `UpdateContactRoutingBehavior`, `UpdateContactRoutingCriteria`, `GetMetricData`, `CheckMetricData`, `CreateCallbackContact`, `UpdateContactCallbackNumber` |
| Transfers and other flows | `TransferToFlow`, `TransferParticipantToThirdParty`, `InvokeFlowModule`, `EndFlowModuleExecution`, `EndFlowExecution`, `DisconnectParticipant`, `UpdateContactEventHooks` |
| Outbound and messaging | `CompleteOutboundCall`, `CheckOutboundCallStatus`, `PutDialRequest`, `GetOutboundCommunicationStatus`, `StartOutboundChatContact`, `StartOutboundEmailContact`, `SendOutboundEmail`, `SendSMS`, `SendWhatsAppMessage`, `CreateContact` |
| Contact data | `UpdateContactAttributes`, `UpdateFlowAttributes`, `UpdateContactData`, `TagContact`, `UntagContact`, `UpdatePreviousContactParticipantState`, `ResumeContact`, `CreatePersistentContactAssociation` |
| Authentication and Voice ID | `AuthenticateParticipant`, `StartVoiceIdStream`, `CheckVoiceId` |
| Customer profiles | `GetCustomerProfile`, `CreateCustomerProfile`, `UpdateCustomerProfile`, `AssociateContactToCustomerProfile`, `GetCustomerProfileObject`, `GetCalculatedAttributesForCustomerProfile`, `GetCustomerProfileRecommendations`, `CheckSegmentMembershipForCustomerProfile` |
| Cases and tasks | `CreateCase`, `GetCase`, `GetCaseId`, `UpdateCase`, `CreateTask`, `UpdateContactTaskTemplate` |
| Lambda | `InvokeLambdaFunction`, `PutLambdaInvokeRequest`, `LoadLambdaFunctionResult` |
| Recording, media and logging | `UpdateContactRecordingBehavior`, `UpdateContactRecordingAndAnalyticsBehavior`, `UpdateContactMediaStreamingBehavior`, `UpdateContactMediaProcessing`, `UpdateContactTextToSpeechVoice`, `UpdateFlowLoggingBehavior` |

*The final README keeps the module's existing section per use case (for example "Routing a contact to an agent",
"Offering a callback instead of a wait"). They follow the same patterns as above and are omitted here.*

#### What this library checks

Connect Customer validates a flow when it is created, and it is the authority on what a valid flow is. This
library follows three rules about what it checks before that:

- **Errors** for mistakes the service can't see, or that follow from what a parameter means and so can never become
  valid.
- **Warnings** you can acknowledge, for a current service limit the library knows about (the number of actions in
  a flow), and for an action no flow reaches, which would otherwise be left out of the content without notice.
- **Nothing** for everything else. Ranges, formats, combinations the service rejects, feature-gated parameters,
  and which actions a flow type or flow module may contain all reach Connect Customer and are rejected there, at
  deployment time. The service's rules change without a CDK
  release, so a copy of them here would drift.

Values that resolve later, such as JSONPath references and tokens, are never checked.

Synthesis fails for:

- a builder call that would silently overwrite an earlier one: `next` twice on the same action, the same error or
  branch routed twice, or two actions with the same identifier;
- an action with a missing transition: a `Loop` with only one of its two branches, a `Compare` with no
  conditions, or an action with no `next`;
- a JSONPath reference that doesn't start with `$.`;
- a combined condition in a shape Connect Customer rejects, such as a mix of simple and combined conditions,
  because which form is sent is decided by this library rather than by you;
- a reference whose unit isn't the one its time limit reads;
- a value that can't be right whatever the service does: percentages adding up to more than 100, a negative or
  fractional count, a DTMF key other than `0`-`9`, `*` and `#`, or a required collection (tags, attributes,
  messages, routing steps) passed empty.

#### Limits

Connect Customer limits a flow to 250 actions, and rejects a larger one with an empty error message. Synthesis
warns about a flow over that limit, on its start action, and the warning can be acknowledged if the limit has been
raised. Through CloudFormation, a flow's content is limited to 256,000 characters; that limit is part of the
resource's schema, which CDK's template validation already checks. Splitting logic into flow modules is the usual
way to stay under the limits.

---

Ticking the box below indicates that the public API of this RFC has been
signed-off by the API bar raiser (the `status/api-approved` label was applied to the
RFC pull request):

```
[ ] Signed-off by API Bar Raiser @xxxxx
```

## Public FAQ

### What are we launching today?

A new experimental module, `@aws-cdk/aws-connect-flow-builder-alpha`, that builds the content of Connect Customer
contact flows and flow modules from typed constructs. It covers the 82 actions of the Connect Customer
[flow language](https://docs.aws.amazon.com/connect/latest/devguide/flow-language-actions.html), and its output is
the `content` string of the existing `CfnContactFlow` and `CfnContactFlowModule` resources. It adds no new
CloudFormation resources and changes no existing module.

### Why should I use this feature?

Use it if you define Connect Customer contact flows or flow modules with the CDK and today maintain them as flow
language JSON, hand-written or exported from the flow designer. With this module:

- **You write actions, not JSON.** Each action is a construct with typed properties and documentation in your
  editor. Identifiers, `NextAction` references and the `Actions` array are generated, so a renamed or deleted
  action can't leave a dangling reference.
- **Required error branches are handled.** Connect Customer rejects a flow in which an action leaves a required
  error unrouted. The module routes any you leave out to the action's default transition, as the flow designer
  does.
- **Some mistakes fail at synthesis, not deployment.** Connect Customer reports a rejected flow through
  CloudFormation with an empty error message. The module catches the mistakes that produce a valid document but
  the wrong flow: a missing required branch, a builder call that overwrites an earlier one, and a JSONPath
  reference without `$.`.
- **Flows can be reviewed and reused like other code.** A flow is ordinary TypeScript (or Python, Java, C#, Go),
  so it can be reviewed line by line, shared as a function or construct, and parameterized per environment, for
  example with a different queue in each stage.

If you already have a flow as JSON, keep passing it to `content` directly; you can move it to the module later,
one flow at a time.

## Internal FAQ

### Why are we doing this?

CDK users who define Connect Customer today get no help with the part of the configuration that changes most: the
flows. `CfnContactFlow.content` is an opaque string, so the choice is between hand-writing flow language JSON and
exporting it from the flow designer and checking in the export. Either way:

- References between actions are bare identifier strings, so renaming or removing an action breaks the flow
  silently until deployment.
- Connect Customer enforces per-action rules that are hard to find, such as which error branches an action must
  route. A flow that breaks one is rejected with `InvalidContactFlowException`, and through CloudFormation that
  exception arrives with an empty message. The reason is only visible in the API response body.
- Exported JSON is hard to review and can't be parameterized per stage without string templating.

The flow language is a stable, versioned document format (`"Version": "2019-10-30"`), which makes it a good fit
for a typed builder, in the same way `iam.PolicyDocument` builds IAM policy documents.

### Why should we _not_ do this?

- **Size.** 82 action constructs and their parameter types is a large API surface to review and maintain.
- **Tracking the service.** The flow language gains actions and parameters without a CDK release. Until the
  module catches up, users can't express new features with it. The escape hatch is the one users have today:
  hand-written content passed straight to the L1.
- **Gated features.** Some actions and parameters are only available on instances where Connect Customer has
  enabled them, for example combined `Compare` conditions. The module can't know an instance's features at
  synthesis, so on other instances these fail at deployment, as hand-written JSON would.
- **The status quo works.** Users can keep exporting flows from the flow designer. The module doesn't replace the
  designer for people who prefer to build flows visually.

### What is the technical solution (design) of this feature?

- **Actions are constructs.** Each flow-language action type has a construct class of the same name. Identifiers
  default to the construct id, or come from the optional `identifier` prop.
- **The flow is a graph.** `NonTerminalAction` holds the default transition (`next`), error transitions
  (`addErrorTransition`) and condition transitions, exposed through per-action branch methods (`when`,
  `whenDtmf`, ...). Terminal actions have no transitions.
- **Rendering.** `FlowContent.forFlow(start)` / `forModule(start)` walks the graph breadth-first from the start
  action, collects each reachable action once, and serializes the flow language document. `render()` returns
  it as a string token resolved at synthesis, so transitions added later are included. Module content also gets
  the `Settings` block a module requires.
- **Required errors.** Each action declares the errors Connect Customer requires it to route. Any the user doesn't
  route are rendered pointing at `next`.
- **Values.** `ParameterValue` is a literal or a JSONPath reference. Parameters the service requires to be
  literal take plain types. Time limits are the exception: all of them take a `DurationValue`, a `Duration` or a
  JSONPath reference that names its unit (`secondsFromJsonPath`, `millisecondsFromJsonPath`,
  `minutesFromJsonPath`), checked against the unit the parameter reads. 13 of the 22 accept a reference today;
  typing all of them alike means one that starts accepting a reference later needs no breaking change. Each of the
  other 9 documents that Connect Customer currently rejects a reference.
- **jsii-friendly API.** Mutually exclusive options are factory classes, parameters that are only valid together
  are grouped in one struct, and there are no union types.
- **Validation in three tiers.** Errors for what the service can't see and for values that follow from a
  parameter's meaning; an acknowledgeable warning for the action limit; nothing for the service's own ranges,
  formats and gated rules, which change without a CDK release (see *What this library checks*).

**Naming.** Classes use the flow language's action type names verbatim, for example `SendSMS` and
`TransferParticipantToThirdParty`, so that users can match a construct to the flow language reference and to
flow logs. `SendSMS` breaks the CDK convention of PascalCase acronyms (`SendSms`). We keep the service's name for
consistency across all 82 actions.

**Prototype.** The module is implemented in a draft pull request, aws/aws-cdk#40036. jsii build, eslint, awslint and rosetta
strict are clean, and there are 348 unit tests and an integration test. Every action was validated against the
live `CreateContactFlow` API on a real instance during development, including the rendered output of combined
conditions.

### How do actions refer to other resources?

Parameters that name another resource, such as `InvokeLambdaFunction.lambdaFunction`, `TransferToFlow.contactFlow`
or the `promptId` of message actions, take a value class for that kind of resource. Connect Customer accepts each of
them either as a fixed resource or as a reference resolved at contact time, for example a flow ARN held in a contact
attribute, so a construct reference alone can't express them. Each value class offers both, plus a string escape
hatch:

```ts
declare const fn: lambda.IFunction;
declare const end: connectflows.DisconnectParticipant;

const lookup = new connectflows.InvokeLambdaFunction(this, 'LookUpCustomer', {
  lambdaFunction: connectflows.LambdaFunctionValue.fromFunction(fn),
  // or LambdaFunctionValue.fromJsonPath('$.Attributes.handlerArn'), or LambdaFunctionValue.fromString('arn:aws:lambda:...')
  invocationTimeLimit: connectflows.DurationValue.of(Duration.seconds(3)),
});
lookup.next(end);
```

| Value class | Built from |
| --- | --- |
| `LambdaFunctionValue` | `lambda.IFunctionRef` |
| `ContactFlowValue` | `connect.IContactFlowRef` |
| `FlowModuleValue` | `connect.IContactFlowModuleRef` |
| `HoursOfOperationValue` | `connect.IHoursOfOperationRef` |
| `QueueValue` | `connect.IQueueRef` |
| `AgentValue` | `connect.IUserRef` |
| `PromptValue` | `connect.IPromptRef` |
| `ViewValue` | `connect.IViewRef` |
| `TaskTemplateValue` | `connect.ITaskTemplateRef` |
| `DataTableReferenceValue` | `connect.IDataTableRef` |
| `UserPoolValue` | `cognito.IUserPoolRef` |
| `BotAliasValue` | `lex.IBotAliasRef` |

Each class is its own type, so a queue can't be passed where a function is expected. Where a parameter takes a bare
id rather than an ARN (prompts, views, task templates and agents), the id is taken from the resource's ARN.

A Lambda function must also be associated with the Connect Customer instance before a flow can invoke it. That is
a separate resource (`CfnIntegrationAssociation`), which `render()` can't create because it doesn't know the
instance.

### Is this a breaking change?

No. This is a new module and changes no existing API.

### What alternative solutions did you consider?

- **Resource L2s (`ContactFlow`, `ContactFlowModule`) wrapping the L1s.** Deferred. They would also need an
  instance reference, tags, grants and metrics (`ContactFlowErrors`, `ContactFlowFatalErrors`), none of which is
  needed to build content. They can be added later on top of `FlowContent`.
- **A Mixin that sets `content`.** This is what the CDK guidelines prescribe for logic that sets an L1 property.
  Not offered in the first release. `content` is a required L1 property that is replaced as a whole, so a Mixin that
  sets it needs a placeholder value that still synthesizes if `.with()` is forgotten; a value works with every L1 and
  escape hatch (precedent: `iam.PolicyDocument`). A Mixin would see the L1 it is applied to, so it could tell a flow
  from a module by itself and create supporting resources, such as the integration association for each Lambda
  function the flow invokes. The explicit `forFlow` / `forModule` choice already prevents the first mistake, and
  managing the instance's integrations is left to users for now. See the *mixin analysis* appendix.
- **A fluent builder** (`flow.message(...).then(...)`). Rejected: chained methods returning `this` don't work
  well in jsii languages, and the CDK guidelines discourage them.
- **Wrapping JSON input** (`FlowContent.fromJsonString`, `fromFile`). Dropped: JSON content is passed straight to
  the L1, so a wrapper adds nothing.
- **Validating ranges and formats client-side.** Rejected: duplicating the service's rules means drifting from
  them. During development, the flow language documentation itself was wrong in several places that only the
  live service revealed.

### What are the drawbacks of this solution?

- Users still configure the L1 resource (instance, name, type, tags) themselves.
- The module lags the service. New actions and parameters need a CDK release.
- Feature-gated actions and parameters fail at deployment on instances without the feature.
- A reference passed to one of the 9 time limits that Connect Customer requires to be fixed fails at deployment,
  not at compile time. This is the price of keeping those parameters forward-compatible; their documentation says
  so.

### What is the high-level project plan?

1. RFC review and API bar raiser sign-off.
2. One pull request adding the module as `-alpha`, with unit tests, integration tests by feature area and the
   README.
3. Gather feedback during the alpha. Before the module is stabilized, add the minimal resource-level surface CDK
   requires: L2s or Mixins for `AWS::Connect::ContactFlow` and `AWS::Connect::ContactFlowModule`, for example the
   Mixin listed in the open issues. Which one will be decided with the CDK team based on alpha feedback.

The Amazon Connect team owns the module. When the flow language changes, the team updates the module to
match: new actions and parameters, and changes to existing ones.

### Are there any open issues that need to be addressed later?

- **Typed flow module inputs and outputs.** `ExternalInvocationConfiguration`, which lets a module be invoked as a
  tool, is a property of `CfnContactFlowModule` and is set there today. What the content builder doesn't model yet is
  what such a module usually needs from its content: typed inputs, outputs and custom result branches. These can be
  added later as an optional argument to `FlowContent.forModule` without breaking the API.
- **Resource L2s**, if users ask for them.
- **Generating the parameter layer** of the action classes from the service's internal model of the flow language,
  through a published schema or code generated on the Amazon side, to keep parameter names and shapes in step with
  the service. Branch methods, required errors and which parameters accept references stay hand-written.
- **A Mixin alongside `render()`**, for example `cfnFlow.with(content.integrations())`, that could create the
  integration association for each Lambda function as an opt-in. Adding it later is non-breaking.

## Appendix

### A. Mixin analysis

Analysis of `AWS::Connect::ContactFlow` and `AWS::Connect::ContactFlowModule` against the
[Mixins, Facades and Traits](https://github.com/aws/aws-cdk/blob/main/docs/MIXINS_DESIGN_GUIDELINES.md)
guidelines (`aws/aws-cdk` main at `f1e0fd3`, 2026-12-02).

**Existing mixins.** Both resources have only the generated `CfnContactFlowPropsMixin` /
`CfnContactFlowModulePropsMixin`. There are no hand-written mixins for either, and the one experimental Connect
mixin covers EventBridge events.

| Property or feature | Direction | Logic? | Placement under the guidelines | In this RFC |
| --- | --- | --- | --- | --- |
| `content` | inward | yes | standalone Mixin | yes, as a value (`FlowContent.render`) |
| module `settings` | inward | yes | standalone Mixin | no |
| module `externalInvocationConfiguration` | inward | no | `CfnPropsMixin` (exists) | no |
| `instanceArn`, `name`, `description`, `state`, `type`, `tags` | inward | no | `CfnPropsMixin` (exists) | no |
| `ContactFlowErrors` / `ContactFlowFatalErrors` metrics | outward | n/a | Facade | no |

**Deviation: `content` is a value, not a Mixin.** The guidelines place logic that sets an L1 property in a
standalone Mixin, and the closest precedent, `s3.BucketPolicyStatements`, does so for a policy document.
`content` differs in two ways: it is a required L1 property, so a Mixin needs a placeholder value that still
synthesizes if `.with()` is forgotten, and it is replaced as a whole rather than added to. The design follows
`iam.PolicyDocument` instead: build the document, pass it as a value. The cost is that `render` can't check that
module content is applied to a module, which the explicit `forFlow` / `forModule` choice covers instead.

### B. What is checked at synthesis

Every check the module makes, by error code. Anything not listed is left to Connect Customer.

| Category | Checks |
| --- | --- |
| A builder call would overwrite an earlier one | `ActionAlreadyHasNext`, `DuplicateActionIdentifier`, `DuplicateErrorTransition`, `DuplicateLoopBranch`, `DuplicateMessageInterruption`, `DuplicateOptedOutBranch`, `DuplicateOutboundCallStatusBranch`, `DuplicateSegmentMembershipBranch`, `DuplicateVoiceIdBranch`, `DuplicateFlowModuleTransition`, `DuplicateContactEventHook`, `DuplicateBranch`, `WaitForMultipleEvents` |
| A transition the action needs is missing | `ActionMissingNext`, `LoopMissingBranch`, `AuthenticateParticipantMissingBranch`, `OutboundCallStatusMissingBranch`, `SegmentMembershipMissingBranch`, `VoiceIdMissingBranch`, `CompareWithoutConditions`, `CheckMetricDataWithoutConditions`, `InvokeFlowModuleWithoutTransitions`, `EmptyFlowModuleTransitionName` |
| A reference that would be read as literal text | `InvalidJsonPath`, `ConditionSubjectNotJsonPath` |
| A reference in the wrong unit | `DurationUnitMismatch` |
| A combined condition in a shape the API can't render correctly | `CombinedConditionCount`, `CombinedConditionWithoutSubject`, `NestedCombinedCondition`, `CompareMixedConditions`, `CompareConditionWithSubject`, `CompareCombinedWithComparisonValue`, `CompareWithoutComparisonValue`, `TooManyCombinedConditions` |
| A value that follows from a parameter's meaning | `InvalidDistributionPercentage`, `InvalidLoopCount`, `InvalidConnectionAttempts`, `InvalidParticipantInputMaximumLength`, `InvalidDtmfKey`, `InvalidInputTerminationSequence`, `TagContactWithoutTags`, `UntagContactWithoutTagKeys`, `UpdateContactAttributesWithoutAttributes`, `UpdateFlowAttributesWithoutAttributes`, `IterativeMessagesEmpty`, `EmptyRoutingCriteriaSteps` |
| **Warning:** a flow over Connect Customer's action limit | `@aws-cdk/aws-connect-flow-builder-alpha:tooManyActions` |
| **Warning:** an action no flow reaches | `@aws-cdk/aws-connect-flow-builder-alpha:unreachableAction` |

The combined-condition row checks service rules directly: whether a condition names its own subject, and whether
`comparisonValue` is sent, are decided by this API rather than by the user's JSON, so the module checks that the
combination it renders is one Connect Customer accepts. The action limit is a warning because it is a current
service limit, which the service reports with an empty error message when exceeded.
