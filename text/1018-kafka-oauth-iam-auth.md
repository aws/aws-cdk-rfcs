# OAuth and IAM authentication for self-managed Kafka event sources

- **Original Author(s)**: @ainafee-amzn
- **Tracking Issue**: #1018
- **API Bar Raiser**: @TBD

Lambda event source mappings for self-managed Apache Kafka can now authenticate with OAuth 2.0 (SASL/OAUTHBEARER),
with IAM, and with IAM-issued OAuth tokens. They can also authenticate to a Confluent schema registry with OAuth.
CDK users can't select any of these from the L2 today. This RFC adds them to `SelfManagedKafkaEventSource` and
`ConfluentSchemaRegistry`, and explains where each new value comes from, since most of them are defined by the
user's identity provider or Kafka platform rather than by AWS. The Lambda authentication types are launched. This RFC
mirrors their names and rules and doesn't revisit them.

## Working Backwards

### CHANGELOG

```
feat(lambda-event-sources): support OAuth and IAM authentication for self-managed Kafka event sources
```

### README

The following sections are added under **Kafka** in the `aws-lambda-event-sources` README, after the existing
self-managed Kafka authentication examples.

#### Choosing an authentication method

| Your brokers accept | Use | What Lambda presents | Credentials you store |
| --- | --- | --- | --- |
| OAuth 2.0 tokens from your identity provider | `AuthenticationMethod.OAUTHBEARER_AUTH` | An access token that Lambda requests from your identity provider | OAuth client credentials, in a Secrets Manager secret |
| OAuth 2.0 tokens, and trust AWS as an OpenID Connect (OIDC) identity provider | `AuthenticationMethod.IAM_OAUTHBEARER_AUTH` | A short-lived AWS web identity token for the execution role | None |
| IAM (an Amazon MSK cluster that you reach through your own networking setup, such as a custom domain name in front of your brokers or a connection from another account) | `AuthenticationMethod.IAM_AUTH` | Connections signed with the execution role's credentials | None |

#### Where the values come from

None of the OAuth values below are AWS resources, and CDK can't look them up. They come from the system that issues
the token (your identity provider) or the system that checks it (your brokers). Copy them from those systems'
configuration. Only the client credentials in the first row are secret, and they go in Secrets Manager. The other
values are identifiers, so they're safe to keep in code.

| Value | CDK property | Comes from | Example |
| --- | --- | --- | --- |
| Token endpoint, client ID, client secret (or private key) | `secret` (JSON fields in the secret) | Your identity provider, from the client you registered for Lambda | `https://idp.example.com/oauth2/token` |
| Scope | `oauthBearerConfig.scope` | Your identity provider. The scope that Lambda requests when it asks for a token. Scopes are defined by your identity provider, not by Lambda or Kafka. | `['kafka:read', 'kafka:write']` |
| Audience | `oauthBearerConfig.audience` | Your brokers. The audience that Lambda requests when it asks for a token. Use the audience your brokers are configured to accept. | `https://kafka.example.com` |
| Logical cluster ID | `oauthBearerConfig.logicalCluster` | Your brokers. The logical cluster ID that Lambda sends to your brokers as a SASL extension. Only set it if your brokers require it. | `my-logical-cluster` |
| Identity pool ID | `oauthBearerConfig.identityPool` | Your brokers. The identity pool ID that Lambda sends to your brokers as a SASL extension. Only set it if your brokers require it. | `my-identity-pool` |

Every field in `oauthBearerConfig` is optional with `OAUTHBEARER_AUTH`. Set only the ones your identity provider or
brokers ask for. Values can be tokens, for example from `ssm.StringParameter.valueForStringParameter()`.

#### OAuth (OAUTHBEARER_AUTH)

Store your OAuth client credentials in a Secrets Manager secret, in the same Region as the function. The secret is a
JSON document with `oauthTokenEndpointUrl` and `oauthClientId`, plus either `oauthClientSecret` (client credentials
grant) or `oauthClientEmail` and `oauthPrivateKey` (JWT bearer grant). See
[Configuring the OAuth secret](https://docs.aws.amazon.com/lambda/latest/dg/kafka-cluster-auth.html#smaa-auth-oauth-secret)
for all fields. A secret is required, including when the brokers are in a VPC. CDK grants the execution role read
access to it.

The following example reads from a cluster that accepts tokens from your identity provider:

```ts
import { Secret } from 'aws-cdk-lib/aws-secretsmanager';
import { SelfManagedKafkaEventSource, AuthenticationMethod } from 'aws-cdk-lib/aws-lambda-event-sources';

declare const myFunction: lambda.Function;

// Created outside of CDK, so the client secret never appears in code
const oauthSecret = Secret.fromSecretNameV2(this, 'OAuthSecret', 'kafka/oauth-client');

myFunction.addEventSource(new SelfManagedKafkaEventSource({
  bootstrapServers: ['kafka-broker-1.example.com:9093', 'kafka-broker-2.example.com:9093'],
  topic: 'orders',
  secret: oauthSecret,
  authenticationMethod: AuthenticationMethod.OAUTHBEARER_AUTH,
  startingPosition: lambda.StartingPosition.TRIM_HORIZON,
  oauthBearerConfig: {
    scope: ['kafka:read'],                 // defined by your identity provider
    audience: 'https://kafka.example.com', // accepted by your brokers
    logicalCluster: 'my-logical-cluster',  // only if your brokers require it
    identityPool: 'my-identity-pool',      // only if your brokers require it
  },
}));
```

CDK sends the scopes to Lambda as a single space-separated value, which is the format OAuth uses. If your brokers
present a certificate signed by a private CA, also set `rootCACertificate`.

#### IAM authentication (IAM_AUTH)

Use `IAM_AUTH` for an Amazon MSK cluster that you reach through your own networking setup, registered as a
self-managed source. Turn on IAM access control on the cluster. No secret is used. The execution role is the
credential.

```ts
import { SelfManagedKafkaEventSource, AuthenticationMethod } from 'aws-cdk-lib/aws-lambda-event-sources';

declare const myFunction: lambda.Function;
declare const rootCa: secretsmanager.ISecret;
declare const vpc: ec2.IVpc;
declare const sg: ec2.ISecurityGroup;

myFunction.addEventSource(new SelfManagedKafkaEventSource({
  bootstrapServers: ['kafka.example.com:9098'],
  topic: 'orders',
  authenticationMethod: AuthenticationMethod.IAM_AUTH,
  rootCACertificate: rootCa, // usually needed with a custom domain name
  startingPosition: lambda.StartingPosition.LATEST,
  vpc,
  vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
  securityGroup: sg,
}));
```

A self-managed event source only knows the bootstrap servers, not the cluster ARN, so CDK can't scope cluster
permissions for you. Add them to the execution role:

```ts
declare const myFunction: lambda.Function;

myFunction.addToRolePolicy(new iam.PolicyStatement({
  actions: [
    'kafka-cluster:Connect',
    'kafka-cluster:DescribeGroup',
    'kafka-cluster:AlterGroup',
    'kafka-cluster:DescribeTopic',
    'kafka-cluster:ReadData',
  ],
  resources: [
    'arn:aws:kafka:us-west-2:123456789012:cluster/my-cluster/*',
    'arn:aws:kafka:us-west-2:123456789012:topic/my-cluster/*/orders',
    'arn:aws:kafka:us-west-2:123456789012:group/my-cluster/*/*',
  ],
}));
```

If you use a Kafka topic as an on-failure destination, also grant `kafka-cluster:WriteData` on that topic.

#### IAM with OAuth (IAM_OAUTHBEARER_AUTH)

Use `IAM_OAUTHBEARER_AUTH` when your brokers accept OAuth tokens and trust AWS as an OpenID Connect identity
provider. Lambda gets a short-lived web identity token for the execution role from AWS STS and presents it to the
brokers. No secret is used.

Before you deploy:

1. Turn on IAM outbound identity federation for your account. CDK doesn't manage this account setting.
2. Configure your brokers to trust the AWS token issuer for your account, and to accept an audience you choose.

Set `oauthBearerConfig.audience` to that audience. It's required, and it's the only `oauthBearerConfig` field this
method supports.

```ts
import { SelfManagedKafkaEventSource, AuthenticationMethod } from 'aws-cdk-lib/aws-lambda-event-sources';

declare const myFunction: lambda.Function;

myFunction.addEventSource(new SelfManagedKafkaEventSource({
  bootstrapServers: ['kafka-broker-1.example.com:9093'],
  topic: 'orders',
  authenticationMethod: AuthenticationMethod.IAM_OAUTHBEARER_AUTH,
  startingPosition: lambda.StartingPosition.LATEST,
  oauthBearerConfig: {
    audience: 'kafka-cluster', // the audience your brokers accept
  },
}));
```

CDK grants the execution role `sts:GetWebIdentityToken`, restricted to that audience.

#### OAuth for the Confluent schema registry

`ConfluentSchemaRegistry` accepts `KafkaSchemaRegistryAccessConfigType.OAUTHBEARER_AUTH`. The `secret` uses the same
JSON format as the broker OAuth secret: the token endpoint and client ID, plus either a client secret (client
credentials grant) or a client email and private key (JWT bearer grant). Lambda uses it to get a token and call the
registry. CDK grants the execution role read access to it. The `oauthBearerConfig` values (scope, audience and SASL
extensions) apply only to the brokers, not to the registry. The registry's authentication is independent of the
broker's, so you can combine it with any broker authentication method.

```ts
import { SelfManagedKafkaEventSource, AuthenticationMethod, ConfluentSchemaRegistry } from 'aws-cdk-lib/aws-lambda-event-sources';

declare const myFunction: lambda.Function;
declare const brokerSecret: secretsmanager.ISecret;
declare const registrySecret: secretsmanager.ISecret;

myFunction.addEventSource(new SelfManagedKafkaEventSource({
  bootstrapServers: ['kafka-broker-1.example.com:9093'],
  topic: 'orders',
  secret: brokerSecret,
  authenticationMethod: AuthenticationMethod.OAUTHBEARER_AUTH,
  startingPosition: lambda.StartingPosition.TRIM_HORIZON,
  schemaRegistryConfig: new ConfluentSchemaRegistry({
    schemaRegistryUri: 'https://schema-registry.example.com',
    eventRecordFormat: lambda.EventRecordFormat.JSON,
    authenticationType: lambda.KafkaSchemaRegistryAccessConfigType.OAUTHBEARER_AUTH,
    secret: registrySecret,
    schemaValidationConfigs: [{ attribute: lambda.KafkaSchemaValidationAttribute.VALUE }],
  }),
}));
```

`ManagedKafkaEventSource` accepts the same schema registry configuration.

`EventSourceMapping` exposes the new types as `SourceAccessConfigurationType` constants, for mappings created
without the higher-level event source classes.

---

Ticking the box below indicates that the public API of this RFC has been
signed-off by the API bar raiser (the `status/api-approved` label was applied to the
RFC pull request):

```
[ ] Signed-off by API Bar Raiser @xxxxx
```

## Public FAQ

### What are we launching today?

In `aws-lambda-event-sources`:

- Three new `AuthenticationMethod` values for `SelfManagedKafkaEventSource`: `OAUTHBEARER_AUTH`, `IAM_AUTH` and
  `IAM_OAUTHBEARER_AUTH`.
- A new optional `oauthBearerConfig` property (type `OAuthBearerConfig`, with `scope`, `audience`, `logicalCluster`
  and `identityPool`).
- Synth-time errors for combinations Lambda rejects, and automatic IAM grants for the secret and for STS.

In `aws-lambda`:

- `KafkaSchemaRegistryAccessConfigType.OAUTHBEARER_AUTH`, used by `ConfluentSchemaRegistry`.
- Seven new `SourceAccessConfigurationType` constants: `OAUTHBEARER_AUTH`, `OAUTHBEARER_SCOPE`,
  `OAUTHBEARER_AUDIENCE`, `OAUTHBEARER_LOGICAL_CLUSTER`, `OAUTHBEARER_IDENTITY_POOL`, `IAM_AUTH` and
  `IAM_OAUTHBEARER_AUTH`.
- `SourceAccessConfiguration.uri` becomes optional, because the IAM types have no URI. `EventSourceMapping` checks at
  synth that the types which need a URI have one.

### Why should I use this feature?

Use `OAUTHBEARER_AUTH` if your Kafka brokers authenticate clients with OAuth 2.0 tokens from an identity provider.
Use `IAM_OAUTHBEARER_AUTH` or `IAM_AUTH` if you want to stop storing long-lived Kafka credentials in Secrets Manager
and authenticate with the function's execution role instead.

### How do I know what values to pass?

See "Where the values come from" in the README. In short, the identity provider you registered Lambda with gives you
the token endpoint, client credentials and scopes. Your brokers' OAuth configuration gives you the audience, and the
logical cluster and identity pool IDs if they use them. If a Kafka client already connects to your cluster with
OAuth, its configuration has the values you need.

### Are any of these values secret?

Only the OAuth client credentials, which go in Secrets Manager through the `secret` property. Only the secret's ARN
appears in the template. The scope, audience, logical cluster ID and identity pool ID are identifiers, and they
appear in the CloudFormation template in plain text. Lambda requests the access token itself at runtime, so the token
never appears in your code or template. With the IAM methods, there are no stored credentials at all.

### Can I use these with `ManagedKafkaEventSource`?

The broker authentication methods are for `SelfManagedKafkaEventSource` only, which matches Lambda.
`ManagedKafkaEventSource` keeps its existing authentication options, which are based on the cluster ARN. If you reach
an MSK cluster through a custom domain name or from another account, register it as a self-managed source with
`IAM_AUTH`. Schema registry OAuth works with both event source classes.

## Internal FAQ

### Why are we doing this?

Lambda launched these authentication types for self-managed Kafka, and the L2 can't select them. With an escape
hatch, users have to write the source access configuration entries by hand, put a scope or audience in a field named
`URI`, write the STS policy and its condition themselves, and find out at deploy time which combinations Lambda
rejects.

### Why should we _not_ do this?

Users can use the L1 or `EventSourceMapping` with `SourceAccessConfigurationType.of()`. Most of the new values are
pass-through strings from third-party systems, so the L2 can't make them disappear. It can only document them and
check how they combine. A reviewer could argue that an L2 that passes strings through adds little. The next question
answers that.

### What does the L2 add over the L1?

Here is the same `IAM_OAUTHBEARER_AUTH` event source with the L1:

```ts
declare const fn: lambda.Function;

new lambda.CfnEventSourceMapping(this, 'Mapping', {
  functionName: fn.functionName,
  topics: ['orders'],
  startingPosition: 'LATEST',
  selfManagedEventSource: {
    endpoints: { kafkaBootstrapServers: ['kafka-broker-1.example.com:9093'] },
  },
  sourceAccessConfigurations: [
    { type: 'IAM_OAUTHBEARER_AUTH' },
    { type: 'OAUTHBEARER_AUDIENCE', uri: 'kafka-cluster' },
  ],
});
fn.addToRolePolicy(new iam.PolicyStatement({
  actions: ['sts:GetWebIdentityToken'],
  resources: ['*'],
  conditions: {
    'ForAllValues:StringEquals': { 'sts:IdentityTokenAudience': ['kafka-cluster'] },
  },
}));
```

And with the L2, the user writes only the parts specific to their setup:

```ts
declare const fn: lambda.Function;

fn.addEventSource(new SelfManagedKafkaEventSource({
  bootstrapServers: ['kafka-broker-1.example.com:9093'],
  topic: 'orders',
  startingPosition: lambda.StartingPosition.LATEST,
  authenticationMethod: AuthenticationMethod.IAM_OAUTHBEARER_AUTH,
  oauthBearerConfig: { audience: 'kafka-cluster' },
}));
```

Specifically, the L2:

- **Types the authentication method.** Users pick from `AuthenticationMethod` instead of typing `Type` strings, and
  each value's JSDoc says what it needs.
- **Names the OAuth values.** The L1 puts the scope, audience and SASL extension IDs in a field called `URI`, one
  entry per value. The L2 has named fields and joins the scope list into the space-separated form OAuth expects.
- **Handles the secret.** It renders the secret ARN in the right entry and grants the execution role read access.
  `ConfluentSchemaRegistry` does the same for the registry secret.
- **Writes the STS permission.** For `IAM_OAUTHBEARER_AUTH`, it grants `sts:GetWebIdentityToken` restricted to the
  configured audience with `ForAllValues:StringEquals`, which is AWS's documented pattern. With `ForAnyValue`, which a
  user could easily write by hand, the role could request tokens for extra audiences.
- **Fails at synth for combinations Lambda rejects.** See the validation table below. With the L1, each of these is a
  failed deployment and a rollback.
- **Documents where each value comes from**, which the CloudFormation reference doesn't.

The L2 can't supply the values themselves. They're configuration in the user's identity provider and Kafka platform,
and the README points to where to find them.

### Where do the values come from, and how do they connect to other resources?

The only AWS resources involved are the Secrets Manager secret (an `ISecret`), the execution role (granted
automatically, except for `IAM_AUTH` cluster permissions), and the VPC, subnets and security group for brokers in a
VPC. These are passed as constructs, the same way as for the existing authentication methods.

Everything else lives outside AWS, so there is no L1 or construct to reference:

```
  Identity provider (Okta, Entra ID, ...)          Kafka platform (Confluent Cloud, Apache Kafka)
  ├─ token endpoint, client ID/secret ─► secret    ├─ bootstrap servers ─► bootstrapServers
  └─ scopes ─────────────────► oauthBearerConfig   ├─ expected audience ─► oauthBearerConfig.audience
                                    .scope         ├─ cluster ID (lkc-…) ─► oauthBearerConfig.logicalCluster
                                                   └─ identity pool (pool-…) ─► oauthBearerConfig.identityPool
```

Lambda passes these values through. It sends the scope and audience to the identity provider's token endpoint, and
sends the logical cluster and identity pool IDs to the brokers as SASL extensions. For `IAM_OAUTHBEARER_AUTH`, AWS STS
is the identity provider, so the only value is the audience, which the user agrees on with their brokers.

If users manage these IDs in another tool (for example Confluent's Terraform provider), they can pass them in as
tokens from SSM parameters or `CfnParameter`s. The construct handles tokens: an unresolved scope list is joined with
`Fn::Join`, and the URI check skips unresolved entries.

### What is the technical solution (design) of this feature?

**New `AuthenticationMethod` values** (`aws-lambda-event-sources`, existing TypeScript enum):

```ts
export enum AuthenticationMethod {
  // ...existing values...
  OAUTHBEARER_AUTH = 'OAUTHBEARER_AUTH',
  IAM_AUTH = 'IAM_AUTH',
  IAM_OAUTHBEARER_AUTH = 'IAM_OAUTHBEARER_AUTH',
}
```

**New struct and prop:**

```ts
export interface OAuthBearerConfig {
  /** OAuth scopes to request, as defined by your identity provider. Only with OAUTHBEARER_AUTH. @default - none */
  readonly scope?: string[];
  /** The audience your brokers accept. Required with IAM_OAUTHBEARER_AUTH. @default - none */
  readonly audience?: string;
  /** Logical cluster ID sent as a SASL extension, e.g. lkc-12345. Only with OAUTHBEARER_AUTH. @default - none */
  readonly logicalCluster?: string;
  /** Identity pool ID sent as a SASL extension, e.g. pool-12345. Only with OAUTHBEARER_AUTH. @default - none */
  readonly identityPool?: string;
}

export interface SelfManagedKafkaEventSourceProps extends KafkaEventSourceProps {
  // ...existing props...
  /** @default - none */
  readonly oauthBearerConfig?: OAuthBearerConfig;
}
```

The field names follow the Lambda `Type` values (`OAUTHBEARER_SCOPE`, `OAUTHBEARER_AUDIENCE`,
`OAUTHBEARER_LOGICAL_CLUSTER`, `OAUTHBEARER_IDENTITY_POOL`). `scope` also matches the OAuth spec
([RFC 6749, section 3.3](https://datatracker.ietf.org/doc/html/rfc6749#section-3.3)).

**Why `oauthBearerConfig` is nested.** CDK keeps props flat by default. We nest here because the four fields are one
group in the Lambda contract: they only apply to the two OAuth methods, and they're validated together against the
authentication method (any of them with a non-OAuth method is an error, and only `audience` is allowed with
`IAM_OAUTHBEARER_AUTH`). Grouping them also keeps them out of the way for the five authentication methods that don't
use them. The fields aren't co-dependent on each other, so this is a deliberate exception that we're flagging for the
API Bar Raiser.

**Why `scope` is `string[]`.** Scopes are names the user's identity provider issues. Lambda and Kafka define none.
Confluent's docs use `kafka:read` and `kafka:write` in one example and `kafka:dev` and `kafka:prod` in another, and
Microsoft Entra ID uses `api://<app-id>/.default`. Any constants CDK shipped would be one provider's examples, not
values Lambda understands. A list is the natural shape for several scopes. CDK joins it with spaces into one
`OAUTHBEARER_SCOPE` entry, so users don't need to know the wire format. An empty list renders nothing.

**Rendering.** `SelfManagedKafkaEventSource` builds `SourceAccessConfigurations`:

| Method | Auth entry | OAuth entries |
| --- | --- | --- |
| `OAUTHBEARER_AUTH` | `{ Type: OAUTHBEARER_AUTH, URI: <secret ARN> }` | one entry for each set field: `OAUTHBEARER_SCOPE` (joined), `OAUTHBEARER_AUDIENCE`, `OAUTHBEARER_LOGICAL_CLUSTER`, `OAUTHBEARER_IDENTITY_POOL` |
| `IAM_OAUTHBEARER_AUTH` | `{ Type: IAM_OAUTHBEARER_AUTH }` (no URI) | `OAUTHBEARER_AUDIENCE` |
| `IAM_AUTH` | `{ Type: IAM_AUTH }` (no URI) | none |

VPC and `rootCACertificate` entries are added as for the existing methods.

**Grants in `bind()`:**

- If `secret` is set (required for `OAUTHBEARER_AUTH`), `secret.grantRead(fn)`, as today.
- For `IAM_OAUTHBEARER_AUTH`, `iam.Grant.addToPrincipal` with `sts:GetWebIdentityToken` on `*` and the condition
  `ForAllValues:StringEquals: { sts:IdentityTokenAudience: [audience] }`. AWS's documented policy for this action uses
  `Resource: *` and scopes it with the audience condition key. `ForAllValues` requires every requested audience to
  match, and the API requires at least one audience, so no `Null` guard is needed.
- For `IAM_AUTH`, nothing. The `kafka-cluster:*` actions are scoped to cluster, topic and group ARNs, and a
  self-managed source only has bootstrap servers. A grant on `*` would give the role access to every IAM-enabled
  cluster it can reach, so the README shows the policy to add instead, and the enum JSDoc points to it.

**Synth-time validation** in the `SelfManagedKafkaEventSource` constructor. Each rule matches a Lambda requirement,
so the input would otherwise fail at deploy time:

| Input | Error code |
| --- | --- |
| `OAUTHBEARER_AUTH` without `secret`, with or without a VPC | `OauthBearerRequiresSecret` |
| `secret` with `IAM_AUTH` or `IAM_OAUTHBEARER_AUTH` | `SecretNotAllowedWithIamAuth` |
| `oauthBearerConfig` with any method other than `OAUTHBEARER_AUTH` or `IAM_OAUTHBEARER_AUTH` (including the default) | `OauthBearerConfigRequiresOauthMethod` |
| `IAM_OAUTHBEARER_AUTH` without a non-empty `audience` | `IamOauthBearerRequiresAudience` |
| `IAM_OAUTHBEARER_AUTH` with `scope`, `logicalCluster` or `identityPool` (the error lists the fields to remove; an empty `scope` is ignored) | `IamOauthBearerUnsupportedFields` |

The existing "secret must be set if Kafka brokers accessed over Internet" rule now exempts the two IAM methods.

We considered and left out a check that `logicalCluster` and `identityPool` are set together. Lambda doesn't require
it, they're independent SASL extensions, and Confluent Cloud itself treats the identity pool as optional and the
logical cluster as required only for some cluster types.

Some failures can't be detected at synth: wrong values (a scope the identity provider doesn't issue, an audience the
brokers don't accept), outbound identity federation not turned on, brokers that don't trust the AWS issuer, or
missing `kafka-cluster:*` permissions. These surface when Lambda connects, and the README lists the setup steps.

**`aws-lambda` changes:**

- `SourceAccessConfigurationType` gets the seven constants listed in the Public FAQ.
- `SourceAccessConfiguration.uri` becomes optional
  (`@default - no URI, required for most auth types but not for IAM-based authentication`).
- The `EventSourceMapping` constructor throws `SourceAccessConfigurationUriRequired` when a known type that needs a
  URI (`BASIC_AUTH`, `VPC_SUBNET`, `VPC_SECURITY_GROUP`, `SASL_SCRAM_256_AUTH`, `SASL_SCRAM_512_AUTH`,
  `CLIENT_CERTIFICATE_TLS_AUTH`, `SERVER_ROOT_CA_CERTIFICATE`, `VIRTUAL_HOST` and the five `OAUTHBEARER_*` types) has
  none. It skips an unresolved list, unresolved entries, and custom types from `SourceAccessConfigurationType.of()`.
  This keeps the fail-fast behavior that the required `uri` used to give.
- `KafkaSchemaRegistryAccessConfigType.OAUTHBEARER_AUTH` is added. `ConfluentSchemaRegistry` needs no code change,
  since it already renders the secret ARN and grants read on it. Lambda's schema registry configuration has no scope,
  audience or extension settings, so none are added there.

**Tests.** Unit tests cover the rendering for each method, scope joining (including empty and tokenized lists), the
grants (including a tokenized audience, and no Secrets Manager grant for the IAM methods), each validation rule as a
"fails…" test, and the URI check. Three integration tests (`integ.kafka-oauth`, `integ.kafka-iam-auth`,
`integ.kafka-schema-registry-oauth`) were deployed against the live service, and their snapshots are committed.

### Is this a breaking change?

No for existing apps. The new enum values, prop and constants are additive. Every new error needs a new enum value
or the new prop, except the URI check in `EventSourceMapping`. That check only fires when `uri` is missing, which the
type system rejected until now, and a template without a URI for those types always failed at deploy time. Per the
CDK rules, that justifies synth-time validation without a feature flag.

The jsii compatibility check flags one change: `SourceAccessConfiguration.uri` goes from required to optional
(`weakened:aws-cdk-lib.aws_lambda.SourceAccessConfiguration`). Callers that pass a `uri` are unaffected. Code that
reads `uri` from a `SourceAccessConfiguration`, for example a `StreamEventSource` subclass that inspects
`enrichMappingOptions` output, must now handle `undefined`. This needs an entry in `allowed-breaking-changes.txt` and
maintainer sign-off.

### What alternative solutions did you consider?

1. **An enum-like class for `scope`** (for example `OAuthScope.KAFKA_READ`, `OAuthScope.of('...')`). Rejected
   because there's no set of values to model. Lambda defines no scopes, and each identity provider defines its own:
   Confluent's examples alone include `kafka:read`, `kafka:write`, `kafka:dev` and `kafka:prod`, and Entra ID uses
   `api://<app-id>/.default`. Constants would be one provider's examples presented as if they were Lambda values, and
   most users would call `of()` anyway, which only wraps a string. Users who need help with the values get it from
   the README's "Where the values come from" table.
2. **Rename `scope` to `actions` or `permissions`**, with values like `Actions.READ`. Rejected because scopes aren't
   always actions (OIDC's `openid`, Entra's `.default`), and "scope" is the term in the OAuth spec, the Lambda API and
   every identity provider's console. A different name would make the L2 harder to map to those docs.
3. **Flat props** (`oauthScope`, `oauthAudience`, `oauthLogicalCluster`, `oauthIdentityPool`), as CDK guidance
   prefers. Rejected for the reasons in the design: the fields are one group that's validated as a unit against the
   authentication method. Both shapes are defensible, so the API Bar Raiser should confirm.
4. **Enum-like classes or typed references for `audience`, `logicalCluster` and `identityPool`.** They're IDs of
   resources in the user's identity provider or Kafka platform. There are no values to enumerate and no CDK
   constructs to reference.
5. **Provider presets**, such as `OAuthBearerConfig.confluentCloud({ clusterId, identityPoolId })`. Rejected because
   Lambda is provider-neutral, and CDK would encode a third party's conventions that it doesn't own or test. The
   README keeps its examples provider-neutral, like the Lambda docs. Presets can be added later, without breaking
   changes, if users ask for them.
6. **Model authentication as an enum-like class with factory methods**, such as
   `KafkaAuthentication.oauthBearer({ secret, scope })`, `.iam()` and `.iamOAuthBearer({ audience })`. This would
   make invalid combinations impossible to express. Rejected for this change because `authenticationMethod` and
   `secret` are existing props shared by all seven methods. A second authentication API would mean deprecating them
   for one feature. Synth-time validation gives users an error at the same point with a much smaller API change.
7. **Leave combination checks to Lambda.** Rejected because a deploy-time failure rolls the stack back. CDK should
   fail at synth whenever the input can't deploy.
8. **Auto-grant cluster permissions** (`kafka-cluster:*`) for `IAM_AUTH`, either on `*` or with a new cluster ARN
   prop. A grant on `*` is too broad. A cluster ARN prop would only apply to one method and would overlap with
   `ManagedKafkaEventSource`. Users add the policy in a few lines, and an optional prop can be added later without
   breaking changes.
9. **A typed helper for the OAuth secret's JSON.** Rejected because the existing methods take a plain `ISecret`, and
   users should create the secret outside CDK so the client secret stays out of source code. The README lists the
   fields.

### What are the drawbacks of this solution?

- Users still have to collect the values from their identity provider and Kafka platform. CDK can document where
  they are, but can't fill them in or check that they're correct.
- Combination rules are enforced at synth, not by the type system. Users see an error when they synthesize, not
  while they type.
- `IAM_AUTH` users write their own `kafka-cluster:*` policy.
- `scope: string[]` is a one-way door. If CDK later wanted typed scopes, it would need a new property.
- One allowed breaking change entry for `SourceAccessConfiguration.uri`.
- The enum value `OAUTHBEARER_AUTH` (one word, matching the service) and the type `OAuthBearerConfig` (CDK casing)
  are spelled differently.

### What is the high-level project plan?

1. **RFC:** open a tracking issue and submit this RFC to aws/aws-cdk-rfcs, and agree on the API with the API Bar
   Raiser.
2. **Implementation:** an implementation exists. Apply any API changes from the RFC. README improvements beyond the
   current implementation can follow as a separate docs update.
3. **Release:** publish the change to aws/aws-cdk.

### Are there any open issues that need to be addressed later?

- **VPC permissions for self-managed sources.** `SelfManagedKafkaEventSource` doesn't grant the EC2 network
  interface permissions Lambda needs for brokers in a VPC. This applies to every authentication method and predates
  this change. The integration tests add them by hand.
- **Lambda's published `URI` pattern.** The Lambda and CloudFormation references give the `URI` pattern as
  `[a-zA-Z0-9-\/*:_+=.@-]*`, which has no space. Space-separated scopes are supported (the `integ.kafka-oauth` test
  deploys `kafka:read kafka:write`), so the published pattern should be updated to match.

## Open questions for reviewers

1. **API Bar Raiser.** TBD, to be assigned by the CDK team.

## Appendix

- Lambda: [Configuring cluster authentication methods in Lambda](https://docs.aws.amazon.com/lambda/latest/dg/kafka-cluster-auth.html)
- IAM: [Getting started with outbound identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_getting_started.html)
- Confluent Cloud:
  [OAuth overview](https://docs.confluent.io/cloud/current/security/authenticate/workload-identities/identity-providers/oauth/overview.html)
  and
  [OAuth client configuration reference](https://docs.confluent.io/cloud/current/security/authenticate/workload-identities/identity-providers/oauth/clients/configuration-reference.html)
- OAuth 2.0: [RFC 6749, section 3.3 (access token scope)](https://datatracker.ietf.org/doc/html/rfc6749#section-3.3)
- CloudFormation: `AWS::Lambda::EventSourceMapping SourceAccessConfiguration` and `SchemaRegistryConfig.AccessConfigs`
