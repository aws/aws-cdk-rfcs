# Amazon Connect Flow Builder

* **Original Author(s):**: @prettyp-amazon
* **Tracking Issue**: #1022
* **API Bar Raiser**: TBD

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
  text: connectflows.ParameterValue.fromString('Thanks for calling.'),
});
greeting.next(end);

new connect.CfnContactFlow(this, 'InboundFlow', {
  instanceArn: instance.attrArn,
  name: 'inbound',
  type: 'CONTACT_FLOW',
  content: connectflows.FlowContent.forFlow(greeting).render(this),
});
```

`render` returns the flow language document as a string. It is resolved at synthesis, so transitions you add
after creating the `CfnContactFlow` are still included. The flow's name, type, state, description and tags are
set on `CfnContactFlow` as usual.

A flow you already have as flow language, for example one exported from the flow designer, needs no builder:
pass the JSON string to `content` directly.

#### Flow modules

A flow module is a reusable piece of flow logic that contact flows invoke with `InvokeFlowModule`. Its content
is built the same way, starting with `FlowContent.forModule`:

```ts
declare const instance: connect.CfnInstance;
declare const start: connectflows.NonTerminalAction;

new connect.CfnContactFlowModule(this, 'AuthModule', {
  instanceArn: instance.attrArn,
  name: 'authenticate-caller',
  content: connectflows.FlowContent.forModule(start).render(this),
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
  text: connectflows.ParameterValue.fromString('Please hold.'),
});
message.next(end);
```

An action's identifier is its name in the flow language and in Connect Customer's flow logs. By default a unique
identifier is generated from the construct path. To keep a name of your own, for example one carried over from a
flow built in the flow designer, set `identifier`:

```ts
new connectflows.MessageParticipant(this, 'Greeting', {
  identifier: 'Greeting-Main',
  text: connectflows.ParameterValue.fromString('Thanks for calling.'),
});
```

#### Handling errors

`addErrorTransition` routes the flow somewhere else when an action fails. Use `ActionErrorType.NO_MATCHING_ERROR`
to catch any error that has no more specific handler:

```ts
declare const end: connectflows.DisconnectParticipant;
declare const apology: connectflows.MessageParticipant;

const greeting = new connectflows.MessageParticipant(this, 'Greeting', {
  text: connectflows.ParameterValue.fromString('Thanks for calling.'),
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
  text: connectflows.ParameterValue.fromString('Hello $.Attributes.firstName, welcome back.'),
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

Connect Customer validates a flow when it is created, and it is the authority on what a valid flow is. This library
doesn't re-check the values you pass. A duration outside the service's range, percentages that add up to more than
100, or two properties the service doesn't accept together all reach Connect Customer and are rejected at deployment.

The library checks only the mistakes the service can't see, because a flow containing them still renders as a valid
document:

- a builder call that would silently overwrite an earlier one: `next` called twice on the same action, the same
  error or branch routed twice, or two actions with the same identifier;
- an action with a missing transition: a `Loop` with only one of its two branches, a `Compare` with no
  conditions, or an action with no `next`;
- a JSONPath reference that doesn't start with `$.`.
- a combined condition in a shape Connect Customer rejects, such as a mix of simple and combined conditions,
  because which form is sent is decided by this library rather than by you;
- a flow over the size limits below, because Connect Customer rejects it with an empty error message.

#### Limits

Connect Customer limits a flow to 250 actions and its content to 524,288 characters, and rejects a flow that exceeds
either with an empty error message. Synthesis fails instead, naming the limit. The length is checked when the content
contains no values that resolve later, such as the ARN of a resource in the same app. Splitting logic into flow
modules is the usual way to stay under the limits.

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
  come from the construct path, or from the optional `identifier` prop.
- **The flow is a graph.** `NonTerminalAction` holds the default transition (`next`), error transitions
  (`addErrorTransition`) and condition transitions, exposed through per-action branch methods (`when`,
  `whenDtmf`, ...). Terminal actions have no transitions.
- **Rendering.** `FlowContent.forFlow(start)` / `forModule(start)` walks the graph breadth-first from the start
  action, collects each reachable action once, and serializes the flow language document. `render(scope)` returns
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
- **Minimal validation.** The module checks only what the service can't see (see *What this library checks*).
  Ranges, formats and combinations are left to Connect Customer, which is the authority and changes over time.

**Naming.** Classes use the flow language's action type names verbatim, for example `SendSMS` and
`TransferParticipantToThirdParty`, so that users can match a construct to the flow language reference and to
flow logs. `SendSMS` breaks the CDK convention of PascalCase acronyms (`SendSms`). We keep the service's name for
consistency across all 82 actions.

**Prototype.** The module is implemented in a draft pull request, aws/aws-cdk#40036. jsii build, eslint, awslint and rosetta
strict are clean, and there are 348 unit tests and an integration test. Every action was validated against the
live `CreateContactFlow` API on a real instance during development, including the rendered output of combined
conditions.

### Why do actions take resources as a `ParameterValue` rather than a construct reference?

Parameters such as `InvokeLambdaFunction.lambdaFunction`, `TransferToFlow.contactFlow`,
`InvokeFlowModule.flowModule`, `CheckHoursOfOperation.hoursOfOperation` and the `promptId` of message actions
name another resource. The CDK guidelines prefer construct references (`lambda.IFunctionRef`) for these, but
Connect Customer also accepts each of them as a reference resolved at contact time, for example a flow ARN held in a
contact attribute. A construct reference can't express that, so these take a `ParameterValue`. A resource defined
in the same app is passed by its ARN:

```ts
declare const fn: lambda.IFunction;
declare const end: connectflows.DisconnectParticipant;

const lookup = new connectflows.InvokeLambdaFunction(this, 'LookUpCustomer', {
  lambdaFunction: connectflows.ParameterValue.fromString(fn.functionArn),
  invocationTimeLimit: connectflows.DurationValue.of(Duration.seconds(3)),
});
lookup.next(end);
```

Typed factories such as `ParameterValue.fromFunction(fn)` can be added later without breaking this API.

A Lambda function must also be associated with the Connect Customer instance before a flow can invoke it. That is
a separate resource (`CfnIntegrationAssociation`), which this module does not create.

### Is this a breaking change?

No. This is a new module and changes no existing API.

### What alternative solutions did you consider?

- **Resource L2s (`ContactFlow`, `ContactFlowModule`) wrapping the L1s.** Deferred. They would also need an
  instance reference, tags, grants and metrics (`ContactFlowErrors`, `ContactFlowFatalErrors`), none of which is
  needed to build content. They can be added later on top of `FlowContent`.
- **A Mixin that sets `content`.** This is what the CDK guidelines prescribe for logic that sets an L1 property.
  Rejected: `content` is a required L1 property that is replaced as a whole, so the Mixin form needs a placeholder
  value that still synthesizes if `.with()` is forgotten. A value works with every L1 and escape hatch (precedent:
  `iam.PolicyDocument`). See the *mixin analysis* appendix.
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
3. Gather feedback during the alpha, then stabilize.

The Amazon Connect team owns the module. When the flow language changes, the team updates the module to
match: new actions and parameters, and changes to existing ones.

### Are there any open issues that need to be addressed later?

- **External invocation of modules** (`ExternalInvocationConfiguration`). Available through the L1 today.
- **Warning about unreachable actions.** Actions the graph walk never reaches are silently left out of the
  content.
- **`Exists` and `KeyExists` conditions** inside combined conditions.
- **Resource L2s**, if users ask for them.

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
`iam.PolicyDocument` instead: build the document, pass it as a value. The cost is that `render` takes a `scope`
argument, and can't check that module content is applied to a module.

### B. What is checked at synthesis

Every check the module makes, by error code. Anything not listed is left to Connect Customer.

| Category | Checks |
| --- | --- |
| A builder call would overwrite an earlier one | `ActionAlreadyHasNext`, `DuplicateActionIdentifier`, `DuplicateErrorTransition`, `DuplicateLoopBranch`, `DuplicateMessageInterruption`, `DuplicateOptedOutBranch`, `DuplicateOutboundCallStatusBranch`, `DuplicateSegmentMembershipBranch`, `DuplicateVoiceIdBranch`, `DuplicateFlowModuleTransition`, `DuplicateContactEventHook`, `WaitForMultipleEvents` |
| A transition the action needs is missing | `ActionMissingNext`, `LoopMissingBranch`, `AuthenticateParticipantMissingBranch`, `OutboundCallStatusMissingBranch`, `SegmentMembershipMissingBranch`, `VoiceIdMissingBranch`, `CompareWithoutConditions`, `CheckMetricDataWithoutConditions`, `InvokeFlowModuleWithoutTransitions`, `EmptyFlowModuleTransitionName` |
| A reference that would be read as literal text | `InvalidJsonPath`, `ConditionSubjectNotJsonPath` |
| A combined condition in a shape the API can't render correctly | `CombinedConditionCount`, `CombinedConditionWithoutSubject`, `NestedCombinedCondition`, `CompareMixedConditions`, `CompareConditionWithSubject`, `CompareCombinedWithComparisonValue`, `CompareWithoutComparisonValue`, `TooManyCombinedConditions` |
| A flow over Connect Customer's size limits | `TooManyActions`, `FlowContentTooLong` |

The last two rows are the places the module checks a service rule directly. Whether a condition names its own
subject, and whether `comparisonValue` is sent, are decided by this API rather than by the user's JSON, so the
module checks that the combination it renders is one Connect Customer accepts. The size limits are checked because the service
reports an oversized flow with an empty error message.
