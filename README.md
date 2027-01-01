# CloudFormation Nested Stack Template : Web Application Firewall ACL

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-waf-web-acl/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/47214d24e663a317b9cadee1ab895cc8/raw/cfn-nested-aws-waf-web-acl.json)](https://gist.github.com/subhamay-bhattacharyya/47214d24e663a317b9cadee1ab895cc8)

---

This repository contains a nested CloudFormation template that deploys an AWS WAFv2 Web ACL with AWS managed rule groups, a per-IP rate-based rule, and optional logging to CloudWatch Logs.

## Overview

The template in [`cloudformation/template.yaml`](cloudformation/template.yaml) is designed to be invoked as a **nested stack** from a parent/root CloudFormation stack. Upload it to an S3 bucket and reference it from the parent with `TemplateURL`. The parent then associates the Web ACL with a protected resource (ALB, API Gateway stage, AppSync API, Cognito user pool, or CloudFront distribution).

## Repository Files

- **`cloudformation/template.yaml`**: the WAF nested stack template
- **`cloudformation/parameters.json`**: parameter values for the development environment, used for direct deployments and testing
- **`cloudformation/stack-config.json`**: stack name and file locations used by the CI workflow

## Template Features

- ✅ AWS managed rule groups: IP reputation list, common rule set (OWASP-style protections), known bad inputs, and SQL injection
- ✅ Per-IP rate-based rule that blocks requests above a configurable limit
- ✅ Each managed rule group and the rate-based rule can be turned on or off independently
- ✅ Regional (ALB, API Gateway, AppSync, Cognito) or CloudFront scope
- ✅ Optional WAF logging to CloudWatch Logs, with a created log group (CI builds) or an existing log group you supply
- ✅ Web ACL name built from project, name, environment, and region, with an optional CI suffix
- ✅ Log group retained on stack delete and replacement (`DeletionPolicy: Retain`)
- ✅ Outputs exported for cross-stack references

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ProjectName` | String | `app` | Project prefix for the Web ACL name (lowercase letters, numbers, hyphens; max 20) |
| `WebACLName` | String | `web-acl` | Base name of the Web ACL (letters, numbers, `_`, `-`; max 64). Also used in the log group name |
| `Environment` | String | `devl` | Deployment environment: `devl`, `stag`, or `prod` |
| `CiSuffix` | String | `""` | Optional suffix appended to the Web ACL name (letters, numbers, hyphens; max 20) |
| `WebACLDescription` | String | `WAF Web ACL with managed rules and rate limiting` | Description of the Web ACL (max 256) |
| `Scope` | String | `REGIONAL` | `REGIONAL` for ALB, API Gateway, AppSync, or Cognito; `CLOUDFRONT` only when deploying to us-east-1 |
| `RateLimit` | Number | `2000` | Maximum requests per 5-minute window from a single IP before blocking (minimum 100) |
| `EnableIpReputationRule` | String | `"true"` | Include the AWS managed IP reputation rule group |
| `EnableCommonRuleSet` | String | `"true"` | Include the AWS managed common rule set |
| `EnableKnownBadInputsRule` | String | `"true"` | Include the AWS managed known bad inputs rule group |
| `EnableSQLiRule` | String | `"true"` | Include the AWS managed SQL injection rule group |
| `EnableRateLimitRule` | String | `"true"` | Include the per-IP rate-based rule (uses `RateLimit`) |
| `EnableLogging` | String | `"true"` | Enable WAF logging to CloudWatch Logs |
| `LogRetentionDays` | Number | `30` | Retention period for the WAF log group (1, 3, 5, 7, 14, 30, 60, 90, 180, 365) |
| `CiBuild` | String | `"false"` | `"true"` when deployed by the CI build workflow. CI creates the WAF log group; otherwise the log group must be supplied in `ExternalLogGroupArn` |
| `ExternalLogGroupArn` | String | `""` | ARN of an existing log group whose name starts with `aws-waf-logs-`. Used for logging when `CiBuild` is `"false"`. Leave empty to skip logging |

## Naming

The Web ACL name follows this pattern:

```bash
{ProjectName}-{WebACLName}-{Environment}-{Region}
```

With a CI suffix:

```bash
{ProjectName}-{WebACLName}-{Environment}-{Region}-{CiSuffix}
```

Example: `cfn-nstd-web-acl-devl-us-east-1`

The WAF log group is named `aws-waf-logs-{WebACLName}`, which is required by AWS WAF.

## Logging Behaviour

| `EnableLogging` | `CiBuild` | `ExternalLogGroupArn` | Result |
| --- | --- | --- | --- |
| `false` | any | any | No log group, no logging configuration |
| `true` | `true` | any | Template creates `WebACLLogGroup` and logs to it |
| `true` | `false` | set | Logs to the supplied log group |
| `true` | `false` | empty | No log group and no logging configuration are created |

## Outputs

- `WebACLArn`: Web ACL ARN, exported as `{StackName}-WebACLArn`. Use this to associate the Web ACL with a resource
- `WebACLId`: Web ACL ID
- `LogGroupName`: created WAF log group name (only when the template creates the log group)

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-templates-bucket/cfn-nested-aws-waf-web-acl/template.yaml
```

### 2. Reference from a Parent Stack

```yaml
WafNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://your-cfn-templates-bucket.s3.us-east-1.amazonaws.com/cfn-nested-aws-waf-web-acl/template.yaml
    Parameters:
      ProjectName: myproject
      WebACLName: web-acl
      Environment: devl
      Scope: REGIONAL
      RateLimit: "2000"
      CiBuild: "false"
      ExternalLogGroupArn: arn:aws:logs:us-east-1:123456789012:log-group:aws-waf-logs-myproject-web-acl
    Tags:
      - Key: ManagedBy
        Value: RootStack

WebACLAssociation:
  Type: AWS::WAFv2::WebACLAssociation
  Properties:
    ResourceArn: !Ref ApplicationLoadBalancerArn
    WebACLArn: !GetAtt WafNestedStack.Outputs.WebACLArn
```

### 3. Deploy Directly

`cloudformation/parameters.json` is a flat key/value map, so convert it to the `ParameterKey`/`ParameterValue` list that `create-stack` expects:

```bash
aws cloudformation create-stack \
  --stack-name cfn-nstd-waf-devl \
  --template-body file://cloudformation/template.yaml \
  --parameters "$(jq -c 'to_entries | map({ParameterKey: .key, ParameterValue: .value})' cloudformation/parameters.json)"

aws cloudformation wait stack-create-complete --stack-name cfn-nstd-waf-devl
```

Fetch the Web ACL ARN from the stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name cfn-nstd-waf-devl \
  --query 'Stacks[0].Outputs[?OutputKey==`WebACLArn`].OutputValue' \
  --output text
```

## Validation

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml
```

## Best Practices Implemented

- ✅ AWS managed rule groups for common threats, with each group individually switchable
- ✅ Rate-based blocking per client IP
- ✅ Environment- and CI-aware naming for isolated deployments
- ✅ Log group retained on delete and replacement
- ✅ Logging destination controlled explicitly, so CI and non-CI deployments do not share a log group by accident
- ✅ Exported outputs for cross-stack references

## License

MIT
