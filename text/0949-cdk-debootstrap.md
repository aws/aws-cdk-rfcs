# `cdk bootstrap --destroy` — Reverse CDK Bootstrap

* **Original Author(s):**: @sanjanaravikumar-az
* **Tracking Issue**: [#949](https://github.com/aws/aws-cdk-rfcs/issues/949)
* **API Bar Raiser**: @rix0rrr

There is no supported way to reverse `cdk bootstrap`. Users who stop using CDK
in an account/region, or need to re-bootstrap with a different configuration
must manually empty S3 buckets, delete ECR images, and remove the CloudFormation
stack. This is an error-prone process and leads to broken states.

## Working Backwards

### CHANGELOG

```
feat(cli): add `cdk bootstrap --destroy` to reverse CDK bootstrap
```

### README

#### `cdk bootstrap --destroy`

Removes the CDK bootstrap stack and all associated resources that were created
in an AWS environment when you ran `cdk bootstrap`.

##### Usage

When you want to remove bootstrap resources from your account, run:

```console
$ cdk bootstrap --destroy aws://123456789012/us-east-1
```

Run without arguments to remove the bootstrap resources for all environments
referenced by your CDK app (configured with `--app`, the project's `cdk.json`,
or `~/.cdk.json`), exactly like `cdk bootstrap` targets environments. If no app
is configured, you must name the environment.

```console
$ cdk bootstrap --destroy
```

Before anything is deleted, you are shown which environment and resources will
be removed and asked to confirm (see Confirmation prompt).

##### What it does

When the command finishes, the bootstrap stack and its resources are gone: the
S3 staging bucket, the ECR repository, and all files and images within them,
along with the IAM roles and the SSM version parameter. A customer-managed KMS
key, if you created one, stays pending deletion for a while, and resources
created outside the stack, such as the example permissions boundary policy,
remain (see Known Limitations). You can run `cdk bootstrap` again at any time
to start fresh.

For each environment, the command:

1. Finds the bootstrap stack. If you don't have permission to read it, you get
   an error. If the stack has termination protection enabled, the command stops
   before deleting anything and asks you to disable it first with
   `aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name <toolkit-stack-name> --region <region>`
   (`CDKToolkit` by default).
   It also stops if another stack still imports one of the bootstrap stack's
   exports, and tells you which stacks those are; if that check itself fails,
   it stops too.
2. Looks for stacks in the account/region that were deployed using this
   bootstrap.
3. Shows you what will be deleted and what depends on it, and asks you to
   confirm (see Confirmation prompt).
4. Empties the staging bucket (every version of every file) and deletes it.
5. Deletes the ECR repository along with its images.
6. Deletes the bootstrap stack. This comes last, so if the command is
   interrupted, the stack is still there and a re-run picks up where it stopped.

Stacks deployed with this bootstrap may no longer be deployable or destroyable
through CDK until you bootstrap again, so run `cdk destroy` on any you no longer
need first.

##### Confirmation prompt

You are asked once per environment, and the default answer is no:

```
You are about to destroy the CDK bootstrap stack in:
  Account   : 123456789012
  Region    : us-east-1
  Stack     : CDKToolkit
  Qualifier : hnb659fds

⚠️  The following stacks use this bootstrap. If you no longer need them, answer N and run 'cdk destroy' on them first; once the bootstrap is gone, they may no longer be deployable or destroyable through CDK until you bootstrap again:
  - MyAppStack
  - MyOtherStack
⚠️  Trusted accounts 111111111111, 222222222222 will no longer be able to deploy into this environment.
⚠️  Lookup-trusted account 333333333333 will no longer be able to look up values in this environment.

This will permanently delete all assets in the staging bucket and ECR repository.
The bootstrap stack can be re-created with `cdk bootstrap`, but stored assets cannot be recovered.

Are you sure you want to proceed? (y/N):
```

The `Qualifier` row appears only when the stack has a qualifier, and each ⚠️
warning appears only when it applies. `--yes` skips the prompt, for example in
CI.

##### Flags

| Flag | Description |
| --- | --- |
| `--yes` | Skip the confirmation prompt (global flag) |
| `--toolkit-stack-name` | The bootstrap stack to remove (default: `CDKToolkit`, or `toolkitStackName` in `cdk.json`). This is the only flag that selects the stack. |
| `--qualifier` | Optional. The qualifier is read from the stack; if you also pass one (or set `@aws-cdk/core:bootstrapQualifier` in `cdk.json`) and it differs from the stack's, the command stops before deleting anything. |
| `--profile` | AWS named profile to use (global flag) |

Other `cdk bootstrap` flags not listed here, such as `--trust` or `--tags`, are
ignored with `--destroy`.

##### Idempotency

Safe to re-run; picks up where it stopped.

##### Examples

Remove bootstrap from a specific environment:

```console
$ cdk bootstrap --destroy aws://123456789012/us-east-1
```

Remove bootstrap for all environments referenced by the current CDK app:

```console
$ cdk bootstrap --destroy
```

Skip the prompt (for CI):

```console
$ cdk bootstrap --destroy aws://123456789012/us-east-1 --yes
```

Remove a non-default bootstrap stack:

```console
$ cdk bootstrap --destroy aws://123456789012/us-east-1 --qualifier myqualifier --toolkit-stack-name MyToolkit
```

---

```
[x] Signed-off by API Bar Raiser @rix0rrr
```

## Public FAQ

### What are we launching today?

A `--destroy` flag for `cdk bootstrap` that removes the CDK bootstrap stack and
everything it created in an environment. That means the staging bucket and all
its object versions, the container image repository and its images, the roles
and the version parameter. It's a single command, so you no longer have to
clean up by hand in the right order.

### Why should I use this feature?

`cdk bootstrap --destroy` should be used when:

- You are done using CDK in an account/region and want to remove its bootstrap
  infrastructure (app stacks aren't removed; run `cdk destroy` on them first)
- You need to remove an old bootstrap before re-bootstrapping with a different
  qualifier (trust relationships and permissions boundaries can be changed by
  re-running `cdk bootstrap`)
- You are recycling sandbox/workshop accounts among users and need to return
  them to a clean state
- You need a clean-room environment for integration testing (0-to-100%
  validation)
- You got into a broken bootstrap state (e.g., manually deleted the bucket)
  and need a full reset

## Internal FAQ

### Why are we doing this?

[GitHub Issue #643](https://github.com/aws/aws-cdk-cli/issues/643) has been
open since 2018 and was escalated to P1. Users who attempted manual teardown
ended up with broken states - deleting the bucket without deleting the stack,
or the stack without the bucket, and ended up in a broken deployment state.

### Why should we _not_ do this?

- **Risk of accidental data loss**: Users could destroy bootstrap infrastructure
  that active CDK applications depend on, making those applications
  unmanageable. Unlike `cdk destroy` which is application scoped,
  `cdk bootstrap --destroy` affects every CDK deployment in that
  account/region/qualifier combination.

This risk is mitigated by the dependent stacks warning and the confirmation
prompt.

### What is the technical solution (design) of this feature?

**Command:** `--destroy` is a boolean flag on the existing `bootstrap` command.
It reuses the bootstrap flags `--toolkit-stack-name` and `--qualifier` and the
global `--profile`, and uses base credentials like `cdk bootstrap` (the deploy
role can't empty the bucket). The global `--role-arn`, which `cdk bootstrap`
passes to CloudFormation as the service role for its deployment, is ignored in
destroy mode; cleanup uses your normal credentials.

**Environment selection:** `cdk bootstrap --destroy` uses the same environment
selection behavior as `cdk bootstrap`:

- `cdk bootstrap --destroy aws://123456789012/us-east-1` - targets that
  environment directly
- `cdk bootstrap --destroy` (with an app configured through `--app`, `cdk.json`
  or `~/.cdk.json`) - targets all environments referenced by the app
- `cdk bootstrap --destroy` (no app configured, no arguments) - errors and asks
  for an explicit environment

We do not use an interactive picker. This keeps the command consistent with
`cdk bootstrap` and usable in CI. The risk of targeting the wrong environment is
handled by the confirmation prompt, which shows the account, region and stack
before proceeding. Environments are processed one at a time, because the CLI
can't prompt for several at once.

**Deletion sequence:**

1. Look up the bootstrap stack directly with `DescribeStacks`. We don't use
   `ToolkitInfo.lookup()` here, because it treats any error as "not
   bootstrapped"; an access denied error must be reported as an error. If
   termination protection is enabled, the command aborts before touching
   anything. Otherwise we would wipe the assets and then fail to delete the
   stack, which is the same broken state this RFC exists to fix. The bucket and
   repository names are read from the stack outputs, and the qualifier,
   `TrustedAccounts` and `TrustedAccountsForLookup` from its parameters. The stack is selected only by
   `--toolkit-stack-name`, as in `cdk bootstrap` and `cdk gc`; the qualifier
   doesn't determine the stack name. If a qualifier was given (`--qualifier` or
   the `@aws-cdk/core:bootstrapQualifier` context) and it differs from the
   stack's `Qualifier` parameter, we stop before deleting anything, because the
   user probably meant a different bootstrap stack. Otherwise
   `cdk bootstrap --destroy --qualifier myq --yes` in CI would quietly delete
   `CDKToolkit`. We then call `ListImports` for every
   export in the stack outputs (in the default template, only
   `CdkBootstrap-<qualifier>-FileAssetKeyArn`); if any stack imports one, we
   stop and name the importing stacks, because CloudFormation would refuse the
   stack delete after the assets were already gone. When nothing imports an
   export, CloudFormation returns a `ValidationError` ("Export ... is not
   imported by any stack"); we treat exactly that error as no importers and
   stop on any other error.
2. Check for dependent stacks: a paginated `DescribeStacks` lists the
   stacks in the account/region, and we flag those whose `RoleARN` equals the
   ARN of this bootstrap's `CloudFormationExecutionRole` resource, leaving out
   nested stacks (their root stack is already listed).
   `ListStackResources` returns the role's name, so we build the ARN as
   `arn:<partition>:iam::<account>:role/<name>` (the template sets no role
   path). Stacks deployed with the modern synthesizer deploy through that role,
   so we don't need to scan templates or parameters.
3. Prompt for confirmation with a new confirmation request whose default
   response is `false` (the existing `confirm` factory, which `cdk destroy`
   uses, defaults to `true`). `CliIoHost` prints `(y/n)` for every confirmation
   today, so it is updated to print `(y/N)` when the default is `false`, and to
   pass `{ default: 'n' }` to `promptly.confirm`, which otherwise re-prompts on
   empty input. `--yes` still answers it.
4. Empty the staging bucket and delete it. We delete it ourselves because the
   template gives it `DeletionPolicy: Retain`, so CloudFormation would leave it
   behind when the stack is deleted.
5. Delete the ECR repository with `DeleteRepository` and `force: true`, which
   removes its images too. CloudFormation can't delete it while it still has
   images, because the template doesn't set `EmptyOnDelete`.
6. Delete the CloudFormation stack and wait for the delete to finish. Deleting
   it last means an interrupted run always leaves the stack in place, so a
   re-run can still read the bucket and repository names from its outputs.

**S3 versioned bucket emptying (step 4):** The staging bucket has versioning
enabled. Running `deleteObjects` on current versions is insufficient because
every version of every object and all delete markers must be deleted. This
implementation calls `listObjectVersions` to enumerate all version IDs and
delete markers, then `deleteObjects` with explicit version IDs in batches of
1000. The listing is done by the destroy code itself; it reuses only the
batching of the garbage-collection helpers, which list current objects only
(`listObjectsV2`), delete by key, skip untagged images and log errors. The
command fails on request errors and on any `DeleteObjects` `Errors` entry. The
ECR repository is deleted with `force: true` rather than emptied with
`BatchDeleteImage`, because that fails on images still referenced by an image
index (`ImageReferencedByManifestList`), and CDK repositories contain those.

**Idempotency:** Each step is a no-op when its resource is already gone
(`NoSuchBucket` for the bucket, `RepositoryNotFoundException` for the
repository, and, like `destroyStack()`, a missing stack). The stack is deleted
last, so a re-run after a partial failure still finds it and reads the bucket
and repository names from it. If the stack doesn't exist, there is nothing to
destroy and the command says so.

**Prompt:** Earlier drafts had two sequential prompts: a dependency warning and
a final confirmation. Two prompts in a row mostly teach users to answer "y"
twice, so there is now a single prompt that shows everything needed to decide:
where, which stack, what depends on it, which trusted accounts lose deploy or
lookup access, and that the assets can't be recovered.

**No `--force`:** In `cdk bootstrap`, `--force` already means "always bootstrap,
even if it would downgrade the template version" (it overrides the version
downgrade and template variant checks). Giving it a second meaning under
`--destroy` would be confusing, so skipping the prompt is left to the global
`--yes`, as it is for `cdk destroy` and `cdk gc`.

### Is this a breaking change?

No. This is a new flag that does not affect existing behavior. Plain
`cdk bootstrap` is unchanged.

### What alternative solutions did you consider?

**`cdk debootstrap`:** A new top-level command mirroring the `deploy`/`destroy`
pairing. We rejected it because it adds new command surface and a new term
users have to learn, and it would duplicate bootstrap's environment resolution
and flags.

**`cdk bootstrap --destroy` (chosen):** This is where users look for it, it was
suggested by maintainers in
[aws-cdk-cli#643](https://github.com/aws/aws-cdk-cli/issues/643) (eladb, pahud),
and it reuses bootstrap's environment resolution and flags. An earlier draft
rejected it because `cdk bootstrap --destroy --force` is awkward; that no
longer applies, because the design doesn't use `--force`.

### What are the drawbacks of this solution?

- **A flag that inverts the command:** `--destroy` doesn't just modify what
  `cdk bootstrap` does, it reverses it. The confirmation prompt, which defaults
  to no, keeps this from happening by accident.
- **Dependency detection is best effort:** Stacks deployed with the legacy
  synthesizer or a custom execution role don't use this bootstrap's role ARN,
  so they aren't listed.
- **Cross-account visibility:** If Account B deploys into Account A using A's
  bootstrap roles through the `--trust` flag, then deleting A's bootstrap means
  B would not be able to deploy into A anymore. We warn when `TrustedAccounts`
  or `TrustedAccountsForLookup` is configured, but cannot notify Account B.

### What is the high-level project plan?

1. **CLI wiring:** Add a `destroy` boolean option to the existing `bootstrap`
   command in `packages/aws-cdk/lib/cli/cli-config.ts` (not a new command), and
   regenerate the generated CLI files (`parse-command-line-arguments.ts`,
   `user-input.ts`, `convert-to-user-input.ts`, `cli-type-registry.json`). In
   `cli.ts`, branch on it before `determineBootstrapVersion()` and the
   `--show-template` branch, and call a new `CdkToolkit.bootstrapDestroy()` in
   `cdk-toolkit.ts`. We don't
   declare yargs `conflicts`: in the pinned yargs version, options with a
   default count as set, so a conflict would error on every run.
2. **Implementation in toolkit-lib:** The CLI's bootstrap path doesn't go
   through `Toolkit.bootstrap()`: `CdkToolkit.bootstrap()` calls toolkit-lib's
   `Bootstrapper.bootstrapEnvironment()` directly. The deletion sequence,
   dependency detection and idempotency live next to `Bootstrapper`, used by
   `CdkToolkit.bootstrapDestroy()` and by a separate public
   `Toolkit.bootstrapDestroy()`, which is separate from `bootstrap()` because
   the options differ. The existing `destroyStack()` takes a
   `CloudFormationStackArtifact`, so we factor a stack-name delete-and-wait out
   of it.
3. **Testing:** Integration tests for the happy path and for a re-run after a
   partial failure (including that the stack delete succeeds after the bucket
   and repository are already gone). Unit tests for the prompt contents and the
   dependency detection.
4. **Documentation:** Add `cdk bootstrap --destroy` to the bootstrap section of
   the README.

### Are there any open issues that need to be addressed later?

- **Environment discovery outside an app:** Without a configured app, the command
  requires explicit environment arguments. Whether to support discovering
  bootstrapped environments outside of an app context - by scanning configured
  regions, for example - is a future consideration.
- **Buckets orphaned by a manual stack delete:** If someone deleted the
  bootstrap stack by hand, its retained bucket is left behind and the command
  reports that there is nothing to destroy. Cleaning up such a bucket could be
  added later.

## Appendix

### Known Limitations

| Limitation | Detail |
| --- | --- |
| KMS key deletion delay | The key only exists if you bootstrapped with `--bootstrap-customer-key`. CloudFormation schedules it for deletion with the default 30-day waiting period, so it remains pending until then. |
| S3 Object Lock | The default bootstrap bucket doesn't enable Object Lock. If a custom template or bucket does, retention or legal holds block deletion; clear them (or wait for retention to expire) before retrying. |
| Example permissions boundary | The policy created by `--example-permissions-boundary` lives outside the CloudFormation stack and is not removed. |
| `FileAssetKeyArn` imports | If another stack imports the `CdkBootstrap-<qualifier>-FileAssetKeyArn` export, CloudFormation won't delete the bootstrap stack. The command checks this up front, before deleting anything, and names the importing stacks; remove the import and run it again. |
