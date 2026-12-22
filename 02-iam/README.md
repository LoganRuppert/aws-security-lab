# Lab 2: IAM Least Privilege, Permission Boundaries, and Access Analyzer

All work in this lab was done in the **Workloads** account, region **us-east-1**. Account IDs and the full bucket name are masked.

## Part 1: Least-privilege role

### Goal
Give an application exactly the access it needs (read files from one S3 bucket) and nothing more.

### What I built
- **S3 bucket** `logan-lab-data-XXXXX` with one test file
- **Customer-managed policy** [ReadOneBucket](policies/ReadOneBucket.json)
  - `s3:ListBucket` on the bucket ARN (`arn:aws:s3:::bucket`)
  - `s3:GetObject` on the objects inside it (`arn:aws:s3:::bucket/*`)
- **Role** `AppReadOnlyRole`, trusted by **EC2** (an EC2 instance could assume it), with only ReadOneBucket attached

> Lesson: S3 permissions apply to two different resource types. Listing targets the **bucket**; reading targets the **objects** (`/*`). Mixing them up is a common reason least-privilege policies fail.

### Validation (IAM Policy Simulator)

| Test | Result | Why |
| --- | --- | --- |
| `s3:GetObject` on my bucket | ✅ Allowed | Matches the ReadOneBucket statement |
| `s3:PutObject` / `s3:DeleteObject` on my bucket | ❌ Implicitly denied | Never granted, so denied by default |
| `s3:GetObject` on a different bucket | ❌ Denied | Resource is outside the policy's scope |

> Note: The simulator includes Organizations SCPs by default, and it doesn't send a region, so my RegionLock SCP denied everything. I unticked **AWS Organizations SCPs** to test the IAM policy on its own.

![Own bucket allowed](../docs/screenshots/02-iam/simulator-own-bucket-allowed.png)

![Other bucket denied](../docs/screenshots/02-iam/simulator-other-bucket-denied.png)

## Part 2a: Permission boundary

### Goal
Let a developer role work freely with app services without being able to escalate privileges, even if someone attaches `AdministratorAccess` to it.

### What I built
- **Boundary policy** [DevBoundary](policies/DevBoundary.json): allows S3, Lambda, CloudWatch Logs, DynamoDB, and CloudWatch, and **explicitly denies** removing the boundary itself
- **Role** `DevRole` with `AdministratorAccess` attached **and** DevBoundary set as its permissions boundary

**Key idea:** effective permissions = identity policy ∩ boundary. The boundary is a ceiling, not a grant.

### Validation (IAM Policy Simulator)

| Action | Result | Why |
| --- | --- | --- |
| `s3:CreateBucket` | ✅ Allowed | Allowed by both AdministratorAccess and the boundary |
| `iam:CreateUser` | ❌ Implicitly denied | AdministratorAccess allows it, but the boundary doesn't |
| `ec2:RunInstances` | ❌ Implicitly denied | Outside the boundary |
| `iam:DeleteRolePermissionsBoundary` | ❌ Explicitly denied | The boundary's deny statement stops anyone removing it |

![DevRole boundary simulation](../docs/screenshots/02-iam/boundary-simulation.png)

## Part 2b: IAM Access Analyzer (external access)

### Setup
Created analyzer `lab-external-access` with **zone of trust = current account**, so it flags any resource that something outside this account can reach.

### Initial findings: AWS-managed roles
The analyzer flagged two AWS-managed roles (`AWSManagedAdvancedFeaturesActivationRole` and `AWSManagedAccountManagementAccessRole`) that the management account can assume (`sts:AssumeRole`).

**Decision:** these are created by AWS when advanced features are activated, and are protected by an AWS-managed SCP. The access is expected, so I **archived** both findings as intended rather than modifying them.

![Managed role flagged](../docs/screenshots/02-iam/access-analyzer-managed-role-resource.png)

![Managed role finding details](../docs/screenshots/02-iam/access-analyzer-managed-role-finding.png)

### Detect → fix → verify exercise
1. **Preview before saving:** drafted a bucket policy granting another account `s3:GetObject`. The S3 policy editor's **Preview external access** showed the finding *before* the policy was saved.

   ![Preview external access](../docs/screenshots/02-iam/access-analyzer-preview.png)

2. **Detect:** saved the policy. Access Analyzer raised an **Active** finding: an external AWS account had read access.

   ![Active finding](../docs/screenshots/02-iam/access-analyzer-active.png)

3. **Fix:** deleted the bucket policy.
4. **Verify:** the bucket dropped off the active list, and the CLI confirmed the finding's status changed to **RESOLVED**.

   ![No active findings](../docs/screenshots/02-iam/access-analyzer-resolved.png)

   ```text
   $ aws accessanalyzer list-findings-v2 --analyzer-arn <analyzer-arn> \
       --filter '{"status": {"eq": ["RESOLVED"]}}' --output table
   Resource: arn:aws:s3:::logan-lab-data-XXXXX   Status: RESOLVED
   ```

   ![RESOLVED in CLI](../docs/screenshots/02-iam/access-analyzer-resolved-cli.png)

> Lesson: **archive** means "this access is intended, stop alerting." **Resolved** means "the access no longer exists." Treating them differently keeps the findings list meaningful.

## Mistakes and fixes
- **"Invalid principal in policy"** when saving the bucket policy: I'd used a placeholder account ID. Bucket policies require a real principal, so I used my management account.
- **Placeholder left in a CLI command:** ran `list-findings-v2` with `PASTE-ARN-HERE` still in it. The validation error made the cause obvious; I re-ran it with the real analyzer ARN.

## Deferred
- **Cross-account role with External ID:** waiting on the Security account (account quota increase pending).
