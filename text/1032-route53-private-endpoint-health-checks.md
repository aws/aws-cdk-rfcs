# Route 53 private endpoint health checks: `HealthCheckSource` L2 and `healthCheckSource` on `HealthCheck`

* **Original Author(s):**: @kevinafrica-aws
* **Tracking Issue**: #1032
* **API Bar Raiser**: TBD

Amazon Route 53 private endpoint health checks need two L1 resources, a hand-built
list of subnet entries with Availability Zone IDs, and manual security group wiring;
this RFC adds a `HealthCheckSource` L2 to `aws-cdk-lib/aws-route53` and a
`healthCheckSource` property on the existing `HealthCheck` L2 so a private endpoint
health check is two short construct calls.

## Working Backwards

### CHANGELOG

```
feat(route53): private endpoint health checks with HealthCheckSource
```

### README

The sections below are added to the `aws-route53` README, under the existing
"Health Checks" heading.

#### Private endpoint health checks

A private endpoint health check monitors an endpoint that is reachable from your VPC
but not from the internet, such as an internal load balancer or an on-premises server
reached through the VPC. Route 53 sends the health check requests from a *health
check source*: a set of network interfaces that Route 53 creates in subnets of your
VPC.

Create a `HealthCheckSource` in the VPC, then pass it to a `HealthCheck`:

```ts
declare const vpc: ec2.Vpc;
declare const loadBalancer: elbv2.ApplicationLoadBalancer; // internal

const source = new route53.HealthCheckSource(this, 'Source', { vpc });

new route53.HealthCheck(this, 'HealthCheck', {
  type: route53.HealthCheckType.HTTP,
  fqdn: loadBalancer.loadBalancerDnsName,
  resourcePath: '/health',
  healthCheckSource: source,
});

// allow the health check requests to reach the endpoint
source.connections.allowTo(loadBalancer, ec2.Port.tcp(80));
```

Setting `healthCheckSource` makes the health check a private endpoint health check.
One health check source can serve up to 200 health checks of endpoints that are
reachable from its VPC.

By default, the source uses one subnet in each of up to three Availability Zones of
the VPC, and a new security group with no outbound rules. Use `connections` to allow
traffic to each endpoint you check.

##### Subnets

A health check source needs one subnet in each Availability Zone it uses: three in
most Regions, and two in Regions where Route 53 uses two Availability Zones for
private endpoint health checks, such as US West (N. California).

By default, the source uses the VPC's `PRIVATE_ISOLATED` subnets, one per
Availability Zone. If the VPC has none, it uses the `PRIVATE_WITH_EGRESS` subnets,
and if it has none of those, the `PUBLIC` subnets. If the VPC spans more than three
Availability Zones, the source uses the first three.

The source only needs to reach the endpoints it checks, so it does not need a route
to the internet. If your endpoints are reached through routes that exist only on
other subnets, such as a transit gateway attachment, choose those subnets with
`vpcSubnets`.

Use `vpcSubnets` to choose a different subnet group, specific Availability Zones, or
specific subnets:

```ts
declare const vpc: ec2.Vpc;
declare const subnetA: ec2.Subnet;
declare const subnetB: ec2.Subnet;
declare const subnetC: ec2.Subnet;

new route53.HealthCheckSource(this, 'IsolatedSource', {
  vpc,
  vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_ISOLATED },
});

new route53.HealthCheckSource(this, 'PinnedZonesSource', {
  vpc,
  vpcSubnets: { availabilityZones: ['us-east-1a', 'us-east-1b', 'us-east-1c'] },
});

new route53.HealthCheckSource(this, 'ExplicitSubnetsSource', {
  vpc,
  vpcSubnets: { subnets: [subnetA, subnetB, subnetC] },
});
```

A selection that names no subnet type or group, such as `PinnedZonesSource` above,
uses the same default subnet type as no selection: isolated subnets first.

The selection must cover at least two Availability Zones. A selection that covers
exactly two produces a warning, because most Regions require three. If you list
specific subnets, list two or three, each in a different Availability Zone.

A VPC defined in a stack that has no account and Region gets only two Availability
Zones. Set `env` on the stack so that the VPC, and the health check source, can use
three.

##### Subnets from an imported VPC

Route 53 identifies each subnet of a health check source by its Availability Zone ID,
such as `use1-az1`. For subnets defined in your app, including subnets defined in
another stack of the same app, the construct reads the ID from the subnet and you
don't need to do anything.

For a VPC that you look up or import, the construct cannot read the Availability Zone
ID, so synthesis fails if you leave the choice of subnets to the default or to
`vpcSubnets`. List the subnets with `subnetConfigurations` and give the ID of each one:

```ts
const vpc = ec2.Vpc.fromLookup(this, 'Vpc', { vpcName: 'shared' });

new route53.HealthCheckSource(this, 'Source', {
  vpc,
  subnetConfigurations: [
    {
      subnet: ec2.Subnet.fromSubnetId(this, 'SubnetA', 'subnet-0a1b2c3d4e5f60001'),
      availabilityZoneId: 'use1-az1',
    },
    {
      subnet: ec2.Subnet.fromSubnetId(this, 'SubnetB', 'subnet-0a1b2c3d4e5f60002'),
      availabilityZoneId: 'use1-az2',
    },
    {
      subnet: ec2.Subnet.fromSubnetId(this, 'SubnetC', 'subnet-0a1b2c3d4e5f60003'),
      availabilityZoneId: 'use1-az4',
    },
  ],
});
```

An Availability Zone ID can also be a value that is resolved at deployment, such as a
CloudFormation export or a Systems Manager parameter. This lets the stack that owns
the VPC publish the IDs, with nothing looked up when you synthesize:

```ts
const vpc = ec2.Vpc.fromVpcAttributes(this, 'Vpc', {
  vpcId: Fn.importValue('SharedVpcId'),
  availabilityZones: ['us-east-1a', 'us-east-1b', 'us-east-1c'],
  isolatedSubnetIds: [
    Fn.importValue('SharedSubnetIdA'),
    Fn.importValue('SharedSubnetIdB'),
    Fn.importValue('SharedSubnetIdC'),
  ],
});

new route53.HealthCheckSource(this, 'Source', {
  vpc,
  subnetConfigurations: [
    { subnet: vpc.isolatedSubnets[0], availabilityZoneId: Fn.importValue('SharedSubnetZoneIdA') },
    { subnet: vpc.isolatedSubnets[1], availabilityZoneId: Fn.importValue('SharedSubnetZoneIdB') },
    { subnet: vpc.isolatedSubnets[2], availabilityZoneId: Fn.importValue('SharedSubnetZoneIdC') },
  ],
});
```

List two or three subnets, each in a different Availability Zone. You can't use
`subnetConfigurations` together with `vpcSubnets`.

An Availability Zone ID identifies the same physical zone in every AWS account, while
a zone name such as `us-east-1a` can map to a different zone in each account. To find
the ID of a subnet's zone, look at the subnet in the Amazon VPC console or run
`aws ec2 describe-subnets`. For a subnet defined in your app, the construct always
uses the subnet's own Availability Zone ID and ignores an `availabilityZoneId` that
you give for it.

##### Security groups

By default, the construct creates one security group for the source, with no outbound
rules. The source can't reach anything until you allow it. Use `connections` to allow
traffic to each endpoint that you check:

```ts
declare const vpc: ec2.Vpc;
declare const instance: ec2.Instance;
declare const loadBalancer: elbv2.ApplicationLoadBalancer;
declare const endpoint: ec2.InterfaceVpcEndpoint;

const source = new route53.HealthCheckSource(this, 'Source', { vpc });

// endpoints that have a security group: adds the outbound rule on the source
// and the matching inbound rule on the endpoint
source.connections.allowTo(instance, ec2.Port.tcp(8080));
source.connections.allowTo(loadBalancer, ec2.Port.tcp(443));
source.connections.allowTo(endpoint, ec2.Port.tcp(443));

// endpoints without a security group to reference, such as on-premises servers
source.connections.allowTo(ec2.Peer.ipv4('10.20.0.0/24'), ec2.Port.tcp(443));
```

For a peer that is an IP address range or a prefix list, `allowTo` adds only the
outbound rule on the source. Make sure that the endpoint, and any firewall in front
of it, allows traffic from the subnets of the source.

To use your own security groups, pass between 1 and 10 with `securityGroups`. The
construct applies them to every subnet of the source. For example, you can make the
source a member of the security group of the endpoints:

```ts
declare const vpc: ec2.Vpc;
declare const appSecurityGroup: ec2.SecurityGroup;

new route53.HealthCheckSource(this, 'Source', {
  vpc,
  securityGroups: [appSecurityGroup],
});

// members of a security group can reach each other only if the group allows it
appSecurityGroup.connections.allowInternally(ec2.Port.tcp(8080));
```

###### IPv6 endpoints

To check an endpoint by its IPv6 address, define the health check source in
dual-stack subnets. Route 53 gives the source an IPv6 address in each subnet that has
an IPv6 CIDR block when it creates the source, so the subnets must be dual-stack
before you deploy the source.

A rule that references a security group, such as
`source.connections.allowTo(loadBalancer, port)`, covers IPv4 and IPv6. A rule for an
address range covers one address family, so an IPv6 endpoint needs its own rule:

```ts
declare const source: route53.HealthCheckSource;

source.connections.allowTo(ec2.Peer.ipv6('2001:db8:1234:1a00::/64'), ec2.Port.tcp(443));
```

If you pass your own security groups, make sure that they have outbound rules for
IPv6. A CDK security group that allows all outbound traffic allows IPv4 only, unless
you also set `allowAllIpv6Outbound`.

##### Using a health check source

Pass the source to any health check of type `HTTP`, `HTTPS`, `HTTP_STR_MATCH`,
`HTTPS_STR_MATCH` or `TCP`:

```ts
declare const source: route53.HealthCheckSource;

new route53.HealthCheck(this, 'ApiHealthCheck', {
  type: route53.HealthCheckType.HTTPS,
  fqdn: 'api.internal.example.com',
  resourcePath: '/health',
  healthCheckSource: source,
});

new route53.HealthCheck(this, 'DatabaseHealthCheck', {
  type: route53.HealthCheckType.TCP,
  ipAddress: '10.0.1.25',
  port: 5432,
  healthCheckSource: source,
});
```

A private endpoint health check runs only from the AWS Region of its health check
source, and its status, CloudWatch metrics and alarms are in that Region. Route 53
doesn't measure latency for it, so you can't set `measureLatency` to `true` or list
any `regions` together with `healthCheckSource`.

A health check of type `CALCULATED`, `CLOUDWATCH_METRIC` or `RECOVERY_CONTROL` can't
have a health check source. Route 53 also doesn't accept a private endpoint health
check as a child of a calculated health check.

Route 53 currently requires a private endpoint health check, its health check source,
and the records that use the health check to be in the same AWS account. See
[Private endpoint health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html)
in the *Amazon Route 53 Developer Guide*.

Adding `healthCheckSource` to an existing health check, or removing it, replaces the
health check: CloudFormation deletes it and creates a new one with a new ID. Changing
`healthCheckSource` from one source to another source in the same AWS Region updates
the health check in place. You can't change it to a source in a different Region.

##### Updating a health check source

You can't change the VPC, subnets or security groups of a health check source.
Changing any of them replaces the source: CloudFormation creates a new source,
points the health checks at it, and then deletes the old one. During the update your
account needs room for one more source than it ends up with, so the update fails if
the account is already at its quota of health check sources (5 by default). Tags and
the rules of a security group can change without replacing the source.

That order needs the source and its health checks in one stack. When the health
checks are in other stacks, CloudFormation refuses to replace a source whose ID those
stacks import. Add the new source next to the old one, deploy, point the health
checks at it, deploy, and then remove the old source.

##### Permissions and quotas

The role that CloudFormation uses to deploy the stack, which by default is the
CloudFormation execution role that `cdk bootstrap` creates, needs the
`iam:CreateServiceLinkedRole` permission to create or delete a health check source, even when the service-linked
role already exists. See
[Using service-linked roles for private endpoint health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/using-service-linked-roles-private-endpoint-health-checks.html)
in the *Amazon Route 53 Developer Guide*.

Each account can have a limited number of health check sources, and each source
supports a limited number of health checks. Share one source among the health checks
in a VPC. See
[Quotas](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html)
in the *Amazon Route 53 Developer Guide*.

##### Tags

Use `tags` to tag the health check source. `Tags.of(source).add()` also works.

```ts
declare const vpc: ec2.Vpc;

new route53.HealthCheckSource(this, 'Source', {
  vpc,
  tags: { team: 'network' },
});
```

##### Template validation

The template validation that new CDK apps turn on with the
`@aws-cdk/core:validateAgainstDefaultRules` feature flag might not know the
`AWS::Route53::HealthCheckSource` resource type, or the `EndpointType` and
`HealthCheckSourceId` properties of a health check, yet. Synthesis then fails with
`Unknown resource type 'AWS::Route53::HealthCheckSource'` and
`Additional properties are not allowed`. The template is valid. Acknowledge the two
rules on the constructs they are reported for:

```ts
declare const source: route53.HealthCheckSource;
declare const healthCheck: route53.HealthCheck;

Validations.of(source).acknowledge({
  id: 'CloudFormation-Validate::F3006',
  reason: 'AWS::Route53::HealthCheckSource is a valid resource type',
});
Validations.of(healthCheck).acknowledge({
  id: 'CloudFormation-Validate::F3002',
  reason: 'EndpointType and HealthCheckSourceId are valid health check properties',
});
```

##### Referencing an existing health check source

To use a health check source that is defined outside your app, reference it by its
ID or by its ARN:

```ts
const byId = route53.HealthCheckSource.fromHealthCheckSourceId(
  this, 'SourceById', 'a1b2c3d4-5678-90ab-cdef-EXAMPLE22222');

const byArn = route53.HealthCheckSource.fromHealthCheckSourceArn(
  this, 'SourceByArn',
  'arn:aws:route53:::healthchecksource/a1b2c3d4-5678-90ab-cdef-EXAMPLE22222');

new route53.HealthCheck(this, 'HealthCheck', {
  type: route53.HealthCheckType.HTTP,
  fqdn: 'internal.example.com',
  healthCheckSource: byId,
});
```

A referenced source has `healthCheckSourceId` and `healthCheckSourceArn`. It has no
`healthCheckSourceStatus`, and no `connections`, because the construct doesn't know
its security groups. Manage the security group rules where the source is defined.

## Mixins

This RFC proposes no hand-written mixins. The VPC, subnets and security groups of a
health check source are required and can't change after creation, so they are props
of the L2, and `healthCheckSource` on `HealthCheck` passes two values through to the
L1. See "How are features decomposed into building blocks?" in the Internal FAQ.

### Using L1 Property Mixins

For L1 properties that the L2 does not expose, use the generated property mixins
from `@aws-cdk/cfn-property-mixins`. For example, the L2 applies the same security
groups to every subnet. To give each subnet its own list, set the full subnet list on
the L1:

```ts
import { CfnHealthCheckSourcePropsMixin } from '@aws-cdk/cfn-property-mixins/aws-route53';

declare const source: route53.HealthCheckSource;
declare const groupA: ec2.SecurityGroup;
declare const groupB: ec2.SecurityGroup;

source.with(new CfnHealthCheckSourcePropsMixin({
  healthCheckSourceConfig: {
    subnetConfigurationList: [
      {
        subnetId: 'subnet-0a1b2c3d4e5f60001',
        availabilityZoneId: 'use1-az1',
        securityGroupIdList: [groupA.securityGroupId],
      },
      {
        subnetId: 'subnet-0a1b2c3d4e5f60002',
        availabilityZoneId: 'use1-az2',
        securityGroupIdList: [groupB.securityGroupId],
      },
      {
        subnetId: 'subnet-0a1b2c3d4e5f60003',
        availabilityZoneId: 'use1-az4',
        securityGroupIdList: [groupB.securityGroupId],
      },
    ],
  },
}));
```

---

Ticking the box below indicates that the public API of this RFC has been
signed-off by the API bar raiser (the `status/api-approved` label was applied to the
RFC pull request):

```
[ ] Signed-off by API Bar Raiser @xxxxx
```

## Public FAQ

### What are we launching today?

A new L2 construct, `HealthCheckSource`, in the existing stable
`aws-cdk-lib/aws-route53` module. It wraps `AWS::Route53::HealthCheckSource`. We are
also launching a new optional property, `healthCheckSource`, on the existing
`HealthCheck` construct, which turns a health check into a private endpoint health
check.

### Why should I use this feature?

Use it to monitor endpoints that Route 53 health checkers can't reach from the
internet, and to use the result in any Route 53 routing policy that takes a health
check:

* DNS failover between internal load balancers, or between an AWS Region and a data
  center.
* Health checks for services that listen only on private addresses, such as
  databases and internal APIs.
* Health checks for on-premises endpoints that are reachable from a VPC over AWS
  Direct Connect or a VPN.

With the L1 resources you list each subnet with its Availability Zone ID and its
security group IDs, and you set two properties on the health check that must agree
with each other. With the L2 you write `new HealthCheckSource(this, 'Source', { vpc })`
and pass the result to the health check.

### Why is `HealthCheckSource` a separate construct?

A health check source is its own resource with its own lifecycle. One source serves
many health checks, and Route 53 limits the number of sources in an account, so
sources are meant to be shared. A construct of its own lets you define one source per
VPC and pass it to each health check.

## Internal FAQ

### Why are we doing this?

Private endpoint health checks are a new Route 53 feature, and both CloudFormation
resources are available as L1s (`CfnHealthCheckSource` since aws-cdk-lib 2.278.0).
Without an L2, a user has to:

* map each subnet to its Availability Zone ID by hand, because `ec2.ISubnet` has only
  the zone name;
* repeat the security group IDs on every subnet entry and write the security group
  rules with no help from `connections`;
* set `EndpointType` and `HealthCheckSourceId` on the health check through a property
  override, because the `HealthCheck` L2 has no property for them.

The `HealthCheck` L2 is stable and widely used, so users expect to turn on the new
feature there and not drop to the L1.

### Why should we _not_ do this?

* The L1 is usable today, and the feature is new, so demand for an L2 is not yet
  proven by issues on the repository.
* `aws-ec2` has no Availability Zone ID on its subnet types. The L2 works around
  that, which makes the imported-VPC path less smooth than in other VPC-placed L2s.
* The module is stable, so the names and defaults in this RFC can't change after
  release.

### What is the technical solution (design) of this feature?

**`HealthCheckSource`** is a new class in `aws-route53` that extends `Resource` and
implements `IHealthCheckSource` and `ec2.IConnectable`. It renders one
`AWS::Route53::HealthCheckSource`.

* *Subnets.* When `subnetConfigurations` is not set, the construct selects subnets
  with `vpc.selectSubnets({ ...vpcSubnets, onePerAz: true })`. When `vpcSubnets` is
  not set, or sets none of `subnetType`, `subnetGroupName`, `subnetName` and
  `subnets`, it tries
  `PRIVATE_ISOLATED`, then `PRIVATE_WITH_EGRESS`, then `PUBLIC`, and uses the first
  type that the VPC has. Without this, a selection by zone alone would get the
  default of `selectSubnets()`, which prefers `PRIVATE_WITH_EGRESS`. It keeps the first three
  subnets of a selection by type or zone. A list of specific subnets is used as
  given and must have two or three entries.
* *Availability Zone IDs.* For a subnet whose default child is a `CfnSubnet`, the
  construct renders `attrAvailabilityZoneId` of that resource. For any other subnet
  it uses the `availabilityZoneId` from `subnetConfigurations`, which can be an
  unresolved token.
* *Security groups.* When `securityGroups` is not set, the construct defines one
  `ec2.SecurityGroup` with `allowAllOutbound: false`. `connections` wraps the
  security groups. Every subnet entry gets the same list.
* *Pending VPC lookups.* A VPC lookup returns Availability Zone names, never IDs,
  so a looked-up VPC always needs `subnetConfigurations`. When `vpc.selectSubnets()`
  reports `isPendingLookup`, the construct therefore throws
  `MissingAvailabilityZoneId` at once, before the lookup is made, instead of
  passing on the placeholder VPC and failing once the lookup has resolved.

**`HealthCheck.healthCheckSource`** is a new optional property of type
`IHealthCheckSource`. When it is set, the construct renders `EndpointType: PRIVATE`
and `HealthCheckSourceId`, and renders neither `Regions` nor `MeasureLatency`. When
it is not set, the construct renders none of the new properties, so the template is
the same as today.

The construct does not validate the target address. The address ranges that Route 53
accepts for private endpoint health checks are enforced by the service and can
change, and a copy in the construct would lag behind by a CDK release.

No `removalPolicy`, grants or metrics are offered:

* `removalPolicy`: a health check source holds no data. Deleting it removes network
  interfaces that Route 53 recreates with a new source.
* Grants: no other AWS resource needs IAM permissions on a health check source.
* Metrics: a health check source emits no CloudWatch metrics. The metrics of a
  private endpoint health check belong to the health check.

Synth-time validation, the full API and the CloudFormation mapping are in the
appendix.

### How are features decomposed into building blocks?

| Feature | Building Block | Reasoning |
| --------- | --------------- | ----------- |
| VPC and subnets of the source | L2 props | Required and replace-only. The L1 constructor needs them, so there is nothing to compose after construction. |
| Availability Zone ID per subnet | L2 glue | Derived from the subnet or given next to it in `subnetConfigurations`. It has no use apart from the subnet list. |
| Security groups of the source | L2 props | Required by the L1 and replace-only. The default security group is an L2 default, as in the load balancer L2s. |
| `connections` | Trait on the L2 class | `ec2.IConnectable` is implemented by `HealthCheckSource` only. A referenced source does not know its security groups. |
| `healthCheckSourceStatus` | Attribute on the L2 class | The L1 attribute, exposed on `HealthCheckSource` only. A source referenced by ID or ARN has no resource in the template to read it from. |
| `healthCheckSource` on `HealthCheck` | L2 prop | The L2 sets `EndpointType` and `HealthCheckSourceId` in the L1 constructor, next to the other health check properties. The only added logic is validation, which belongs to the L2. |
| Per-subnet security group lists | CfnPropsMixin (generated) | Available to users through `CfnHealthCheckSourcePropsMixin`. |

Why `healthCheckSource` is a property and not a hand-written mixin: the design
guidelines prefer mixins for new features on existing L2s. A hand-written mixin earns
its place when it adds logic that L1 users would otherwise repeat. Here the feature
is two L1 properties. The one conversion, from a construct to its ID, is a single
attribute read on `IHealthCheckSource`. The rule that removes `Regions` and
`MeasureLatency` and the rejection of three health check types are validations of
`HealthCheckProps`, which a mixin applied to the L1 could not see. L1 users can set
both properties directly once the L1 has them.

See Appendix: Proposed Mixin Interfaces for full interface definitions.

### Is this a breaking change?

No. `HealthCheckSource` is a new construct. `healthCheckSource` is optional, and when
it is not set the construct renders exactly the `HealthCheckConfig` that it renders
today, so the templates of existing apps don't change and no feature flag is needed.
`RecordSet.healthCheck` and `cloudfront.Function.keyValueStore` were added the same
way.

### What alternative solutions did you consider?

**How a looked-up or imported subnet gets its Availability Zone ID.**

* *Chosen: an explicit list of `{ subnet, availabilityZoneId }`.* It follows
  `elbv2.NetworkLoadBalancer.subnetMappings`, a list of per-subnet structs that is
  mutually exclusive with `vpcSubnets`, and the regional NAT gateway, where the user
  gives the zone ID in a per-entry struct. It accepts deploy-time values.
* *A map from zone name to zone ID next to `vpcSubnets`.* Less typing with a
  looked-up VPC, but no shipped L2 has a property like it, and it does not work when
  zone names are tokens.
* *Add the zone ID to `ec2.ISubnet` and the VPC context provider.* The better
  long-term fix, and compatible with this design: the construct could then read the
  ID for looked-up subnets too. It is a change to a core module with its own review,
  and `fromVpcAttributes` imports would still need the user to give the ID.
* *A custom resource that calls `ec2:DescribeSubnets`.* Fully automatic, but adds a
  Lambda function and a role to every stack that uses the construct.

**The default security group.**

* *Chosen: one security group with no outbound rules.* A health check source only
  sends requests to known endpoints, which is the position of a load balancer, and
  both load balancer L2s define their security group with `allowAllOutbound: false`
  and open paths through `connections`. It grants the least access, and it does not
  silently leave out IPv6, which an allow-all default would.
* *Allow all outbound,* as `lambda.Function` and `codebuild.Project` do. The minimal
  example would work with no `allowTo` call for IPv4 endpoints, but the source could
  reach everything that the VPC routes to.
* *Require `securityGroups`,* as `lambda.NetworkConnector` does. No default to argue
  about, but the minimal example grows and every user writes the same boilerplate.

**The default subnets.**

* *Chosen: isolated, then private with egress, then public; one per zone; the first
  three zones.* A health check source never needs a route to the internet, so the
  least connected subnets are the right default. Taking the first three zones keeps
  the minimal example working in a VPC with more than three zones; a `Vpc` takes its
  zones from a cached, ordered list, so the first three don't change when zones are
  added.
* *The default of `vpc.selectSubnets()`,* which prefers private subnets with egress,
  as Lambda, EFS and the load balancers do. Consistent with other L2s, but it places
  the source in subnets with internet egress when isolated ones exist.
* *An error when the VPC has more than three zones.* The one-line example would then
  fail for a default VPC in a Region with six zones.

The property is named `vpcSubnets` because that is the name in shipped L2s (Lambda,
RDS, EFS, the load balancers, MSK, `lambda.NetworkConnector`). The design guidelines
write `vpcSubnetSelection`, which no shipped L2 uses.

**How a health check refers to its source.**

* *Chosen: one property, `healthCheckSource?: IHealthCheckSource`.* It can't express
  the invalid combinations of the two L1 properties. The L2 interface is used and not
  the generated `IHealthCheckSourceRef`, because the reference carries only the ARN
  and the L1 property needs the ID. This matches `RecordSet.healthCheck?: IHealthCheck`
  in the same module and needs an exclusion of the `prefer-ref-interface` lint rule,
  as do `vpc`, `securityGroups` and the subnet of a subnet configuration, which need
  the full `ec2` interfaces.
* *`IHealthCheckSourceRef`.* No lint exclusion, and it accepts the L1 directly, but
  the construct would have to split the ARN in the template to get the ID.
* *Separate `endpointType` and `healthCheckSourceId` properties.* Mirrors the L1, and
  lets users write `PRIVATE` with no source, which the service rejects.
* *A separate `PrivateHealthCheck` class.* Clear types, but it duplicates the
  `HealthCheck` surface and splits one resource type across two constructs.
* *A hand-written mixin.* See the decomposition section above.

**How an existing source is referenced.**

* *Chosen: `fromHealthCheckSourceId` and `fromHealthCheckSourceArn`, with
  `connections` on the class only.* The ARN has no account or Region and ends with
  the ID, so each form converts to the other. `lambda.NetworkConnector`,
  `opensearch.Domain` and `rds.DatabaseProxy` also keep `ec2.IConnectable` off the
  interface. This departs from the design guideline that puts `ec2.IConnectable` on
  the construct interface, because a referenced source does not know its security
  groups.
* *`ec2.IConnectable` on the interface, with a `fromHealthCheckSourceAttributes` that
  requires security groups.* EFS and the load balancers do this. A
  `fromHealthCheckSourceAttributes` that returns a connectable source can be added
  later without breaking anything. `ec2.IConnectable` on `IHealthCheckSource` itself
  can't, because a new interface member breaks classes that implement it.

**Stable module or alpha package.** The property on `HealthCheck` has to live in the
stable module, and a stable module can't depend on an alpha package, so an alpha
`HealthCheckSource` could not be passed to it. Both halves ship in the stable module.

### What are the drawbacks of this solution?

* A looked-up or imported VPC needs the Availability Zone ID of each subnet, typed by
  the user or published by the VPC's owner. No other VPC-placed L2 asks for this.
* The default security group is closed, unlike most L2s. A user who forgets the
  `allowTo` call gets a stack that deploys and health checks that fail.
* The default subnet order differs from the `vpc.selectSubnets()` default.
* The construct does not validate target addresses or the number of subnets that a
  Region needs, so some mistakes surface at deployment and not at synthesis.
* Any change to the network configuration of a source replaces it.

### What is the high-level project plan?

One pull request to `aws-cdk-lib` with the construct, the property, unit tests, an
integration test and the README sections. It uses the `endpointType` and
`healthCheckSourceId` properties that `CfnHealthCheck` has had since aws-cdk-lib
2.279.0. The Route 53 health checks team writes the pull request and maintains the
construct afterwards.

One dependency is outside this change. The template validator that the CDK runs at
synthesis, `@aws/cloudformation-validate`, does not yet know the
`AWS::Route53::HealthCheckSource` resource type or the `EndpointType` and
`HealthCheckSourceId` properties of `AWS::Route53::HealthCheck`. In an app that
turns on `validateAgainstDefaultRules`, as new apps do, synthesis fails for these
resources, with the L1s as well as with the L2s, until the validator includes them
or the app acknowledges the two validation rules. The README shows the
acknowledgement. The validator update is tracked in
[cloudformation-validate issue 537](https://github.com/aws-cloudformation/cloudformation-validate/issues/537).

### Are there any open issues that need to be addressed later?

* `availabilityZoneId` on `ec2.ISubnet` and in the VPC lookup, after which the
  construct can read the ID for looked-up subnets.
* A `fromHealthCheckSourceAttributes` with security groups, if users need
  `connections` on a referenced source.
* A `tags` property on `HealthCheck`, which the L2 does not have today. It is out of
  scope for this RFC.

## Appendix: Proposed Mixin Interfaces

No hand-written mixins are proposed. See the decomposition table in the Internal FAQ.

## Appendix: API surface

```ts
/**
 * A Route 53 health check source.
 */
export interface IHealthCheckSource extends IResource, IHealthCheckSourceRef {
  /**
   * The ID of the health check source.
   *
   * @attribute
   */
  readonly healthCheckSourceId: string;

  /**
   * The ARN of the health check source.
   *
   * @attribute
   */
  readonly healthCheckSourceArn: string;
}

/**
 * A subnet of a health check source.
 */
export interface HealthCheckSourceSubnetConfiguration {
  /**
   * The subnet.
   */
  readonly subnet: ec2.ISubnet;

  /**
   * The ID of the Availability Zone of the subnet, for example `use1-az1`.
   *
   * Required for a subnet that is not defined in this app. Ignored, with a
   * warning, for a subnet that is.
   *
   * @default - read from the subnet
   */
  readonly availabilityZoneId?: string;
}

/**
 * Properties of a health check source.
 */
export interface HealthCheckSourceProps {
  /**
   * The VPC in which Route 53 creates the network interfaces of the source.
   */
  readonly vpc: ec2.IVpc;

  /**
   * Which subnets of the VPC to use. The construct uses one subnet per
   * Availability Zone and at most three Availability Zones. The selection
   * must cover at least two Availability Zones.
   *
   * Only for subnets that are defined in this app, because the construct
   * reads the Availability Zone ID from the subnet. For a VPC that is looked
   * up or imported, list the subnets with `subnetConfigurations` instead.
   *
   * A selection that names no subnet type, subnet group or subnets, such as
   * one that only sets `availabilityZones`, uses the default subnet type.
   *
   * @default - PRIVATE_ISOLATED subnets if the VPC has any, otherwise
   * PRIVATE_WITH_EGRESS subnets, otherwise PUBLIC subnets
   */
  readonly vpcSubnets?: ec2.SubnetSelection;

  /**
   * The subnets to use, each with its Availability Zone ID. Two or three
   * entries. Can't be used together with `vpcSubnets`.
   *
   * @default - subnets are selected with `vpcSubnets`
   */
  readonly subnetConfigurations?: HealthCheckSourceSubnetConfiguration[];

  /**
   * The security groups of the network interfaces. Between 1 and 10, applied
   * to every subnet.
   *
   * The security groups must allow outbound traffic to the endpoints that the
   * health checks monitor. The default security group allows none, so every
   * health check that uses the source is unhealthy until you add a rule, for
   * example with `source.connections.allowTo()`.
   *
   * @default - a new security group with no outbound rules
   */
  readonly securityGroups?: ec2.ISecurityGroup[];

  /**
   * Tags of the health check source.
   *
   * @default - no tags
   */
  readonly tags?: { [key: string]: string };
}

export class HealthCheckSource extends Resource implements IHealthCheckSource, ec2.IConnectable {
  public static fromHealthCheckSourceId(
    scope: Construct, id: string, healthCheckSourceId: string): IHealthCheckSource;

  public static fromHealthCheckSourceArn(
    scope: Construct, id: string, healthCheckSourceArn: string): IHealthCheckSource;

  public readonly healthCheckSourceId: string;
  public readonly healthCheckSourceArn: string;
  /** The status of the health check source, such as `CREATE_COMPLETED`. */
  public readonly healthCheckSourceStatus: string;
  public readonly connections: ec2.Connections;

  constructor(scope: Construct, id: string, props: HealthCheckSourceProps);
}

// added to the existing HealthCheckProps
export interface HealthCheckProps {
  /**
   * The health check source from which Route 53 sends the health check
   * requests. Setting it makes the health check a private endpoint health
   * check.
   *
   * @default - the health check is a public health check
   */
  readonly healthCheckSource?: IHealthCheckSource;
}
```

### Validation performed at synth

`HealthCheckSource` (checks that compare values are skipped for unresolved tokens):

| Error | Condition |
| ------- | ----------- |
| `SubnetSelectionConflict` | `vpcSubnets` and `subnetConfigurations` are both set |
| `SubnetListWithOtherSelectors` | `vpcSubnets.subnets` is combined with a subnet type, group name, subnet name, Availability Zones or subnet filters |
| `SubnetConfigurationCount` | `subnetConfigurations` or `vpcSubnets.subnets` does not have two or three entries |
| `MissingSubnet` | an entry of `subnetConfigurations` or `vpcSubnets.subnets` is undefined |
| `DuplicateSubnet` | a subnet is listed more than once |
| `SubnetsNotInDistinctZones` | two listed subnets are in the same Availability Zone |
| `TooFewAvailabilityZones` | the selection covers fewer than two Availability Zones |
| `MissingAvailabilityZoneId` | a subnet is not defined in the app and has no `availabilityZoneId`; or the VPC is looked up and `subnetConfigurations` is not set |
| `InvalidAvailabilityZoneId` | an `availabilityZoneId` is empty or is an Availability Zone name such as `us-east-1a` |
| `SecurityGroupCount` | `securityGroups` is empty or has more than 10 entries |
| `InvalidHealthCheckSourceArn` | the ARN given to `fromHealthCheckSourceArn` has no health check source ID |

Warnings: the source has exactly two subnets; an `availabilityZoneId` is given for a
subnet that is defined in the app.

`HealthCheck`, when `healthCheckSource` is set:

| Error | Condition |
| ------- | ----------- |
| `HealthCheckSourceNotSupportedForType` | `type` is `CALCULATED`, `CLOUDWATCH_METRIC` or `RECOVERY_CONTROL` |
| `RegionsNotSupportedForPrivateHealthCheck` | `regions` lists at least one Region |
| `MeasureLatencyNotSupportedForPrivateHealthCheck` | `measureLatency` is `true` |
| `PrivateEndpointHealthCheckAsChild` | a health check in `childHealthChecks` is defined in the app and has a `healthCheckSource` |

### CloudFormation mapping

```ts
const source = new route53.HealthCheckSource(this, 'Source', { vpc });

new route53.HealthCheck(this, 'HealthCheck', {
  type: route53.HealthCheckType.HTTP,
  fqdn: 'internal.example.com',
  healthCheckSource: source,
});
```

```yaml
SourceSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    VpcId: !Ref Vpc
    # no outbound rules
Source:
  Type: AWS::Route53::HealthCheckSource
  Properties:
    HealthCheckSourceConfig:
      VpcId: !Ref Vpc
      SubnetConfigurationList:
        - SubnetId: !Ref IsolatedSubnet1
          AvailabilityZoneId: !GetAtt IsolatedSubnet1.AvailabilityZoneId
          SecurityGroupIdList: [!GetAtt SourceSecurityGroup.GroupId]
        - SubnetId: !Ref IsolatedSubnet2
          AvailabilityZoneId: !GetAtt IsolatedSubnet2.AvailabilityZoneId
          SecurityGroupIdList: [!GetAtt SourceSecurityGroup.GroupId]
        - SubnetId: !Ref IsolatedSubnet3
          AvailabilityZoneId: !GetAtt IsolatedSubnet3.AvailabilityZoneId
          SecurityGroupIdList: [!GetAtt SourceSecurityGroup.GroupId]
HealthCheck:
  Type: AWS::Route53::HealthCheck
  Properties:
    HealthCheckConfig:
      Type: HTTP
      FullyQualifiedDomainName: internal.example.com
      EndpointType: PRIVATE
      HealthCheckSourceId: !GetAtt Source.HealthCheckSourceId
```

### References

* [AWS::Route53::HealthCheckSource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-route53-healthchecksource.html)
* [AWS::Route53::HealthCheck HealthCheckConfig](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-route53-healthcheck-healthcheckconfig.html)
* [Private endpoint health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html)
* [CDK Design Guidelines](https://github.com/aws/aws-cdk/blob/main/docs/DESIGN_GUIDELINES.md)
* [`health-check.ts`](https://github.com/aws/aws-cdk/blob/main/packages/aws-cdk-lib/aws-route53/lib/health-check.ts)
