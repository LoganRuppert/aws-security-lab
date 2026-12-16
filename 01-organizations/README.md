# Lab 1: AWS Organizations and Service Control Policies

## Structure

- **Root**
  - Management account (billing and organization administration only)
  - Identity Delegated Admin (runs IAM Identity Center; kept outside OUs so guardrails can't lock out logins)
  - **Security OU**: security tooling account (pending account quota increase)
  - **Workloads OU**: application/workload account

## Existing guardrails review

Before adding custom SCPs, I reviewed the AWS-managed policies already in the organization:

- **AdvancedModeRegionRestrictionSecurityControlPolicy** had three statements: `RegionFloor` (allows only us-east-1, us-east-2, us-west-2), `UsWest2Partitional` (limits us-west-2 to a few services), and `UsEast1Partitional` (limited us-east-1 to global services only, which made us-east-2 the account's working region).
- **ManagedAccountSecurityControlPolicy** blocks accounts from leaving the organization and protects AWS-managed IAM roles. I removed a duplicate LeaveOrganization deny from my own policy to avoid redundancy.

## Custom SCPs (attached to Security and Workloads OUs)

| Policy | Purpose |
| --- | --- |
| [ProtectSecurityServices](scps/ProtectSecurityServices.json) | Blocks disabling CloudTrail, GuardDuty, Config, Security Hub, and Access Analyzer (defense evasion) |
| [DenyRootUser](scps/DenyRootUser.json) | Blocks root user activity in member accounts |
| [RegionLock](scps/RegionLock.json) | Denies all regional activity outside us-east-1 except global services |

> Note: IAM Access Analyzer policy validation flagged my original DenyRootUser condition (StringLike on an ARN key). I switched to the ARN-specific `ArnLike` operator per AWS best practice.

## Conflict found and resolved

After attaching my RegionLock SCP (us-east-1 only), EC2 was denied in **every** region. The access-denied details showed "a service control policy explicitly denies the action." Isolation testing (detaching RegionLock) showed the remaining block came from the AWS-managed `UsEast1Partitional` statement. Combined with RegionLock, it left no usable region.

**Fix:** I backed up the original policy ([aws-original-AdvancedModeRegionRestriction.json](scps/aws-original-AdvancedModeRegionRestriction.json)) and removed the `UsEast1Partitional` statement, keeping `RegionFloor` and `UsWest2Partitional` intact ([modified version](scps/AdvancedModeRegionRestriction-modified.json)). RegionLock now enforces us-east-1 for the Security and Workloads OUs.

## Validation

- EC2 in **us-east-1**: works (allowed by all policies)
- EC2 in **us-east-2**: denied by RegionLock (allowed by the AWS-managed policy, so the deny proves my SCP is effective)

**us-east-1 (allowed):**

![EC2 working in us-east-1](../docs/screenshots/01-organizations/us-east-1-allowed.png)

**us-east-2 (denied by RegionLock):**

![RegionLock denying EC2 in us-east-2](../docs/screenshots/01-organizations/regionlock-ohio-denied.png)