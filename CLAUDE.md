# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation repository** that provides a reusable nested stack template for deploying an AWS WAFv2 Web ACL with AWS managed rule groups, a per-IP rate-based rule, and optional WAF logging to CloudWatch Logs.

**Key characteristics:**

- Nested CloudFormation template, referenced from a parent stack via `TemplateURL`
- Web ACL name built from project, name, environment, region, and optional CI suffix
- Each managed rule group and the rate-based rule can be enabled or disabled by parameter
- Logging destination is either a log group created by CI builds or an externally supplied log group ARN
- Log group uses `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain`
- CI build via a reusable GitHub Actions workflow, with changelog and release generation on `main`

## Project Structure

```text
cloudformation/
├── template.yaml                 # Nested template: WAFv2 Web ACL, logging, outputs
├── parameters.json               # Parameter values for direct deployments (flat key/value map)
└── stack-config.json             # Stack name, template file, and parameter file used by CI

.github/workflows/
├── ci.yaml                       # CI build (workflow_dispatch only); calls reusable CI workflow
├── claude.yaml                   # Claude GitHub integration
├── claude-code-review.yaml       # Claude code review
├── create-branch.yaml            # Auto-create feature branches from issues
├── notify.yaml                   # Notifications
└── setup-environments.yaml       # GitHub environment setup

.claude/                          # Claude Code workspace settings and skills
.devcontainer/                    # Dev container setup
CHANGELOG.md                      # Generated changelog
README.md                         # Template documentation and usage examples
```

## Key Files to Understand

### `cloudformation/template.yaml`

**Purpose:** Creates a WAFv2 Web ACL and, optionally, its logging configuration.

**Key parameters:**

- `ProjectName` (default `app`): name prefix, lowercase letters, numbers, hyphens
- `WebACLName` (default `web-acl`): base name; also used in the log group name
- `Environment` (default `devl`): one of `devl`, `stag`, `prod`
- `CiSuffix` (default `""`): optional suffix appended to the Web ACL name
- `Scope` (default `REGIONAL`): `REGIONAL` or `CLOUDFRONT` (CloudFront only in us-east-1)
- `RateLimit` (default `2000`, minimum `100`): requests per 5 minutes per IP
- `Enable*Rule` parameters: toggle each managed rule group and the rate-based rule
- `EnableLogging`, `LogRetentionDays`: logging on/off and retention
- `CiBuild` (default `"false"`): `"true"` makes the template create `WebACLLogGroup`
- `ExternalLogGroupArn` (default `""`): existing `aws-waf-logs-*` log group used when `CiBuild` is `"false"`

**Naming:**

- Web ACL: `{ProjectName}-{WebACLName}-{Environment}-{Region}[-{CiSuffix}]`
- Log group (created only when `CiBuild` is `"true"`): `aws-waf-logs-{WebACLName}`

**Logging conditions:**

- `CreateWebACLLogGroup`: `EnableLogging` and `CiBuild`
- `CreateLoggingConfiguration`: `EnableLogging` and (`CiBuild` or `ExternalLogGroupArn` set)

**Key outputs:**

- `WebACLArn`: exported as `{StackName}-WebACLArn`; used by parents to associate the Web ACL
- `WebACLId`
- `LogGroupName`: only when the template creates the log group

**Metadata:** `WebACL` and `WebACLLoggingConfiguration` carry `com.aws.cloudformation.Context` metadata (`why`, and `must` for constraints whose violation breaks the system). Keep it current when changing those resources.

### `cloudformation/parameters.json`

Flat key/value map used for direct deployments. `create-stack` and `update-stack` need a `ParameterKey`/`ParameterValue` list, so convert it first (e.g. with `jq`). Every key must match a template parameter; an unknown key fails the deployment. When you add, rename, or remove a parameter, update this file in the same change.

### `cloudformation/stack-config.json`

Read by the CI workflow to get `stackName`, `templateFile`, and `parameterFile`.

### `.github/workflows/ci.yaml`

**Triggers:** `workflow_dispatch` only. The `push` and `pull_request` triggers are commented out.

**Phases:**

1. `load-config` reads `cloudformation/stack-config.json`
2. `ci-build` calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` with the `ci` environment and the stack, template, and parameter file values
3. On `main` only: `generate-changelog` (git-cliff) and `create-release` run after `ci-build`

**Note:** The reusable workflow receives the parameter file, not an explicit `CiBuild` input. Whether CI builds set `CiBuild` to `"true"` depends on the values in the parameter file used by CI. Check this before relying on CI-created log groups.

## Testing & Validation

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
jq empty cloudformation/parameters.json
```

Deploy directly (convert the flat parameter map first):

```bash
aws cloudformation create-stack \
  --stack-name cfn-nstd-waf-devl \
  --template-body file://cloudformation/template.yaml \
  --parameters "$(jq -c 'to_entries | map({ParameterKey: .key, ParameterValue: .value})' cloudformation/parameters.json)"
```

## AWS Credentials & Environment Variables

**GitHub environment `ci` variables:**

- `AWS_REGION`: deployment region
- `AWS_ACCOUNT_ID`: account to deploy into
- `OIDC_ROLE_NAME`: IAM role for OIDC trust (`arn:aws:iam::{ACCOUNT_ID}:role/{ROLE_NAME}`)

**OIDC setup:** The CI workflow uses AWS OIDC for keyless auth. The GitHub OIDC provider must trust the specified role.

## Conventional Commits & Release Flow

Commit messages use conventional commits:

```bash
npx cz commit   # if commitizen is available; otherwise write the message by hand
```

Commit types:

- `feat:` → MINOR release
- `fix:` → PATCH release
- `BREAKING CHANGE:` in the body → MAJOR release
- `chore:`, `docs:` → no release

Releases and the changelog run only from `main`, after a successful CI build.

## When Modifying the Template

1. Edit `cloudformation/template.yaml`
2. Add, rename, or remove matching entries in `cloudformation/parameters.json`
3. Update the `Metadata` context on any changed `WebACL` or `WebACLLoggingConfiguration`
4. Run `cfn-lint` and `validate-template`
5. Update `README.md` if parameters, naming, logging behaviour, or outputs change
6. Open a PR with a conventional commit message

## Current Branch

Main is the release branch. Feature work branches from `main` and merges back via PR. Branch naming follows `{type}/CFN-{issue-number}-{slug}` (e.g., `feature/CFN-42-add-encryption`).
