---
name: localstack-deploy
description: Deploy infrastructure to LocalStack using IaC tools. Use when users want to deploy Terraform, CDK, CloudFormation, SAM, or Pulumi to LocalStack, check which resources LocalStack supports before deploying, or need help with lstk deploy, the lstk proxy commands (lstk terraform, lstk cdk, lstk sam, lstk aws), or the pulumilocal wrapper.
---

# Infrastructure as Code Deployment

Deploy AWS infrastructure to LocalStack using popular IaC tools including Terraform, AWS CDK, CloudFormation, SAM, and Pulumi.

## Capabilities

- Deploy Terraform configurations to LocalStack
- Run AWS CDK deployments locally
- Deploy CloudFormation stacks
- Build and deploy AWS SAM applications
- Execute Pulumi programs against LocalStack
- Detect the IaC tool in a workspace, and find resources that LocalStack or your license does not support, before deploying (`lstk deploy detect`)

## Prerequisites

- The `lstk` CLI installed and the emulator running (`lstk start`) — see the `localstack` skill
- The underlying tool on your `PATH`: `terraform`, `cdk`, `sam`, or `aws`. `lstk` proxies them; it does not bundle them.

`lstk` replaces the old `awslocal` / `tflocal` / `cdklocal` / `samlocal` wrappers — you no longer need to `pip install`/`npm install` them. Pulumi is the exception; see [Pulumi](#pulumi).

## Check before deploying

Before you deploy, or edit IaC in a project you have not seen yet, run `lstk deploy detect`. It deploys nothing. It scans the workspace for Terraform, CDK, and SAM/CloudFormation, then reports which tool the project uses and which resources will not deploy.

Detection looks for the standard files in their usual places: `.tf` files, `cdk.json`, a `cdk.out` that `cdk synth` produced, and SAM/CloudFormation templates. It may miss IaC kept anywhere else, for example templates with unusual names, IaC generated at build time, or tools other than these three. Treat the result as a strong hint, not proof. If it disagrees with what the project's files, README, or build scripts show, trust what you can see and pass `--tool` or `--template` explicitly.

Use the global `--json` flag so you can parse the result:

```bash
lstk --json deploy detect --unsupported                # current directory
lstk --json deploy detect --dir ./infra --unsupported
lstk --json deploy detect --dir ./infra --explain      # adds the evidence behind the decision
```

| Flag | Effect |
|------|--------|
| `--dir <path>` | Workspace to scan (default: current directory) |
| `--unsupported` | Adds `data.support.resources`, one entry per resource that will not deploy |
| `--explain` | Adds `data.signals`: each file, line, and rule that matched. Use it when the detected tool is unexpected. |

Start the emulator first (`lstk start`). Your license can only be checked against a running emulator. If none is running, the scan still flags resources that LocalStack does not emulate at all. Resources that need a higher plan are then counted as `supported`, and `licenseChecked` is `false`.

### Reading the JSON

```json
{
  "status": "ok",
  "data": {
    "tools": ["terraform"],
    "matches": [{ "tool": "terraform", "path": "." }],
    "support": {
      "applicable": true,
      "tool": "terraform",
      "analyzed": 3, "supported": 1, "unsupported": 1, "noLicense": 1,
      "licenseChecked": true,
      "modules": { "analyzed": 1, "notAnalyzed": [] },
      "resources": [
        { "address": "aws_appflow_flow.x", "type": "aws_appflow_flow",
          "file": "main.tf", "line": 7, "status": "unsupported" },
        { "address": "aws_eks_cluster.c", "type": "aws_eks_cluster",
          "file": "main.tf", "line": 10, "status": "no_license" }
      ]
    }
  },
  "warnings": [],
  "error": null
}
```

| Field | Meaning |
|-------|---------|
| `data.tools` | IaC tools found at the top level of `--dir`: `terraform`, `cdk`, `sam` (SAM and plain CloudFormation both report `sam`). There can be more than one. |
| `data.matches[]` | Every IaC location found, including subdirectories. `path` is relative to `--dir`; SAM matches also give the `template`. |
| `support.applicable` | `false` means nothing was analyzed. `support.reason` says why. |
| `support.unsupported` | Resources that LocalStack does not emulate |
| `support.noLicense` | Resources that LocalStack emulates but your current plan does not include. This is only meaningful when `licenseChecked` is `true`. |
| `support.resources[]` | Present only with `--unsupported`. Each entry has the IaC `address`, resource `type`, `file`, `line`, and a `status` of `unsupported` or `no_license`. |
| `support.modules.notAnalyzed[]` | Parts that were not scanned. For Terraform these are `module` blocks, local ones included. For CDK it is `cdk.out` when it has not been synthesized. |

On failure, `status` is `"error"`, the exit code is non-zero, and `error.code` / `error.message` explain why (for example `IAC_FILE_NOT_FOUND` for a bad `--dir`).

### Acting on the result

- **`tools` has one entry.** Deploy with that tool, either with `lstk deploy --dir <path>` or with the per-tool commands below.
- **`tools` is empty, but `matches` lists subdirectories.** The IaC lives below `--dir`, as in a monorepo with `infra/` and `api/`. Run detect again with `--dir <match.path>` for each match, because support is analyzed only at the top level of `--dir`.
- **`tools` and `matches` are both empty.** No Terraform, CDK, or SAM/CloudFormation was found in the standard places. That does not prove the project has no IaC, so look through the workspace yourself before you conclude anything. Pulumi is not detected, so check for a `Pulumi.yaml` and see [Pulumi](#pulumi). If the user expected IaC here, run with `--explain`: its `signals` include parse errors, such as a `.tf` file that is not valid HCL.
- **`tools` has more than one entry.** Ask the user which tool to deploy with, then pass `--tool`.
- **`unsupported > 0`.** Before deploying, tell the user which resources will fail, quoting `type`, `file`, and `line`. Ask whether to deploy anyway, remove or stub those resources, or put them behind a variable or condition for local runs.
- **`noLicense > 0`.** These resources need a higher LocalStack plan. Name them, then let the user decide: upgrade, or exclude them locally.
- **`modules.notAnalyzed` is not empty.** A count of zero does not prove the stack is clear. For a CDK app, run `lstk cdk synth` and then detect again. For a local Terraform module, run detect with `--dir` set to the module's `source` path. Report remote modules as unchecked.
- **`licenseChecked` is `false`.** Start the emulator and run detect again before you tell the user that no resource needs a license.

Quick summaries with `jq`:

```bash
lstk --json deploy detect --unsupported | jq '.data.support | {tools, unsupported, noLicense, licenseChecked}'
lstk --json deploy detect --unsupported | jq -r '.data.support.resources[] | "\(.status)\t\(.type)\t\(.file):\(.line)"'
```

## One-command deploy

`lstk deploy` detects the tool the same way `lstk deploy detect` does (Terraform, CDK, or SAM/CloudFormation), then runs it through the matching `lstk` proxy:

```bash
lstk deploy                              # current directory
lstk deploy --dir ./infra
lstk deploy --dir ./infra --tool tf      # force the tool: terraform (tf), cdk, sam
lstk deploy --template template.yaml     # SAM/CloudFormation template; implies --tool sam
```

Use the per-tool commands below when you need tool-specific flags (variables, stack names, destroy).

## Terraform

### Using `lstk terraform` (Preferred)

`lstk terraform` (alias `lstk tf`) runs Terraform against LocalStack by generating a provider-override file, so your `.tf` files need no LocalStack-specific changes.

```bash
lstk terraform init
lstk terraform plan
lstk terraform apply -auto-approve
lstk terraform destroy -auto-approve

# Short alias
lstk tf apply -auto-approve
```

Pass variables with `-var` and read outputs as JSON for follow-up probes:

```bash
lstk terraform apply -auto-approve -var env=dev -var bucket_name=my-bucket
lstk terraform output -json
```

`lstk`-specific flags go **before** the Terraform subcommand:

```bash
lstk terraform --region us-west-2 plan
lstk terraform --account 000000000000 apply
```

| Flag | Default | Notes |
|------|---------|-------|
| `--region <region>` | `us-east-1` | Falls back to `AWS_REGION` |
| `--account <id>` | `test` | 12 digits; falls back to `AWS_ACCESS_KEY_ID` |

Useful environment variables: `AWS_ENDPOINT_URL`, `LSTK_TF_CMD` (binary name, default `terraform`), `LSTK_TF_OVERRIDE_FILE_NAME` (default `localstack_providers_override.tf`), `LSTK_TF_DRY_RUN`.

`lstk terraform` targets the AWS emulator only.

### Manual Provider Configuration (Fallback)

Only use manual provider configuration if `lstk` cannot be used (for example, a CI image that only has `terraform`). This approach requires modifying your Terraform files:

```hcl
# In your provider configuration:
provider "aws" {
  access_key                  = "test"
  secret_key                  = "test"
  region                      = "us-east-1"

  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    # Add other services as needed
  }

  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true
}
```

Note: When using manual configuration, you must list endpoints for each AWS service used in your configuration.

## AWS CDK

Requires AWS CDK CLI `2.177.0` or newer.

```bash
# Bootstrap (first time only)
lstk cdk bootstrap

# Deploy all stacks
lstk cdk deploy --all --require-approval never

# Deploy a specific stack
lstk cdk deploy MyStack

# Synthesize
lstk cdk synth

# Pass context values
lstk cdk deploy --all --require-approval never -c env=dev

# Destroy
lstk cdk destroy --all --force
```

`lstk cdk` accepts `--region <region>` (default `us-east-1`) before the CDK command. There is no `--account` flag — CDK always targets the default account `000000000000`.

Useful environment variables: `AWS_ENDPOINT_URL`, `AWS_ENDPOINT_URL_S3`, `LSTK_CDK_CMD` (default `cdk`), `AWS_REGION`.

## CloudFormation

Use `lstk aws`, which proxies the host `aws` CLI with the endpoint, credentials, and region pre-configured.

```bash
# Create stack
lstk aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml

# Update stack
lstk aws cloudformation update-stack \
  --stack-name my-stack \
  --template-body file://template.yaml

# Delete stack
lstk aws cloudformation delete-stack --stack-name my-stack

# Describe stack
lstk aws cloudformation describe-stacks --stack-name my-stack
```

`create-stack` and `delete-stack` return before the work finishes. Wait for the terminal state, and read the stack events when it fails:

```bash
lstk aws cloudformation wait stack-create-complete --stack-name my-stack
lstk aws cloudformation wait stack-delete-complete --stack-name my-stack
lstk aws cloudformation describe-stack-events --stack-name my-stack \
  --query 'StackEvents[?contains(ResourceStatus, `FAILED`)]'
```

If you would rather use the plain `aws` CLI, run `lstk setup aws` once to write a `localstack` profile into `~/.aws/config` and `~/.aws/credentials`, then use `aws --profile localstack ...`.

## AWS SAM

Requires AWS SAM CLI `1.95.0` or newer.

```bash
lstk sam build
lstk sam validate
lstk sam deploy
lstk sam --region us-west-2 deploy
```

`lstk sam` accepts `--region <region>` (default `us-east-1`) and `--account <id>` (default `000000000000`) before the SAM command.

For a non-interactive deploy (agents, CI), skip the changeset prompt and let SAM create its artifact bucket:

```bash
lstk sam build --cached
lstk sam deploy --stack-name my-app \
  --no-confirm-changeset --no-fail-on-empty-changeset \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --resolve-s3          # or --s3-bucket <bucket>

lstk sam delete --stack-name my-app --no-prompts
```

**Limitation:** image/container-based Lambda (ECR) deploys and nested CloudFormation stacks are not supported by `lstk sam`. For those workflows, install the `samlocal` wrapper (`pip install aws-sam-cli-local`) and use it instead.

## Pulumi

`lstk` has no Pulumi proxy command, so Pulumi still needs the `pulumilocal` wrapper.

### Using `pulumilocal` (Preferred)

```bash
# Requires Python/pip — this is an extra install beyond lstk
pip install pulumi-local

# Use pulumilocal instead of pulumi - no config changes needed
pulumilocal preview
pulumilocal up --yes
pulumilocal destroy --yes
```

### Manual Configuration (Fallback)

Only use manual configuration if `pulumilocal` cannot be installed (e.g., Python/pip is not available in the environment):

```bash
# Configure Pulumi for LocalStack
pulumi config set aws:accessKey test
pulumi config set aws:secretKey test
pulumi config set aws:region us-east-1
pulumi config set aws:endpoints '[{"s3":"http://localhost:4566"}]'
```

```bash
# Deploy with standard pulumi commands
pulumi preview
pulumi up --yes
pulumi destroy --yes
```

## Endpoint Resolution

`lstk aws`, `lstk terraform`, `lstk cdk`, and `lstk sam` probe whether `localhost.localstack.cloud` resolves to `127.0.0.1` and use it when it does; otherwise they fall back to `127.0.0.1:4566`. Override with the `LOCALSTACK_HOST` environment variable.

## Best Practices

- Use the `lstk` proxy commands (`lstk terraform`, `lstk cdk`, `lstk sam`, `lstk aws`) rather than editing endpoints into your IaC files
- Test infrastructure changes locally before deploying to AWS
- Use `lstk start --persist` to retain state across LocalStack restarts
- Snapshot deployed infrastructure with `lstk save` so you can restore it instantly instead of re-deploying — see the `localstack-state` skill
- In CI, add `--non-interactive` to `lstk` commands and set `LOCALSTACK_AUTH_TOKEN`
- After a deploy, confirm the resources with `lstk status` or targeted `lstk aws` describe calls; when a deploy fails, pull the error from the logs (`localstack-logs` skill)
- To validate a whole stack and generate integration tests for it, see the `localstack-infra-test` skill
