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

## Identity and access (Lab 1b)

### How access works in this account

This organization was created with AWS's new sign-up experience (activated to advanced features). IAM Identity Center is managed from a delegated administrator account, uses **AWS Builder ID** as the identity source, and grants access through per-account groups rather than classic permission sets.

### Findings and fixes

| # | Finding | Fix |
| --- | --- | --- |
| 1 | The Builder ID used for daily admin access to all lab accounts had **no MFA** (root had MFA; the everyday login did not). | Registered a **WebAuthn passkey**, a phishing-resistant MFA method. Verified by signing out and back in. |
| 2 | Identity Center MFA was **context-aware** (prompt only when sign-in context changes). | Changed to **always-on** MFA, best practice for administrative access. Existing settings already required MFA registration and allowed only strong methods. |
| 3 | `aws configure sso` returned "No AWS accounts are available," because the access portal only lists permission-set assignments and this account uses group-based project access. | Diagnosed via the access portal (0 accounts listed), then used **`aws login`**, which issues short-lived, auto-rotating credentials from the console session. **No long-term access keys are stored on the workstation.** |

### CLI validation (account IDs masked)

```text
$ aws sts get-caller-identity --profile workload-admin
{
    "Account": "XXXXXXXXXXXX",
    "Arn": "arn:aws:sts::XXXXXXXXXXXX:assumed-role/AccountFullAccessRole/..."
}

$ aws ec2 describe-instances --region us-east-1 --profile workload-admin
{
    "Reservations": []
}

$ aws ec2 describe-instances --region us-east-2 --profile workload-admin
An error occurred (UnauthorizedOperation) ... is not authorized to perform:
ec2:DescribeInstances with an explicit deny in a service control policy:
arn:aws:organizations::XXXXXXXXXXXX:policy/o-XXXXXXXXXX/service_control_policy/p-XXXXXXXX
```

The denial names the exact SCP, which matches the RegionLock policy ID in AWS Organizations.

After Lab 1b, organization administration (including SCP changes) is done through the Builder ID role with MFA; the management account root user is reserved for emergency access only.