# AWS Security Lab

Hands-on AWS security environment built to practice cloud security: multi-account governance, identity, detection, network security, infrastructure as code, automation, and a client-style security assessment.

**Status:** In progress

## Contents

| Folder | What's inside |
| --- | --- |
| [01-organizations](01-organizations) | AWS Organizations, OUs, service control policies, IAM Identity Center, MFA, keyless CLI access |
| [02-iam](02-iam) | Least-privilege policies, permission boundaries, IAM Access Analyzer (cross-account roles with External ID coming next) |
| [03-detection](03-detection) | Organization CloudTrail, GuardDuty, Security Hub CSPM, AWS Config, compliance mapping |
| [04-network](04-network) | VPC design, security groups, NACLs, flow logs, break/detect/fix scenarios |
| [05-terraform](05-terraform) | Network and security baseline as code, reusable modules, CI scanning with Checkov |
| [06-python-audit](06-python-audit) | Python/boto3 account audit tool with tests |
| [07-attack-and-remediate](07-attack-and-remediate) | Auto-remediation, Prowler, flaws.cloud, CloudGoat |
| [08-capstone](08-capstone) | Client-style security assessment report |

## Skills demonstrated

| Lab | Status | Skills |
| --- | --- | --- |
| 01 – Organizations & Identity | ✅ Complete | Multi-account structure with OUs; writing, attaching, and testing service control policies (SCPs); diagnosing an SCP conflict from access-denied errors; reviewing existing guardrails before adding new ones; phishing-resistant MFA (passkey); always-on MFA policy; keyless CLI access with short-lived credentials (`aws login`); documenting findings and evidence |
| 02 – IAM | ✅ Complete* | Least-privilege IAM policies and roles; S3 bucket vs. object permissions; testing with IAM Policy Simulator (and isolating SCP effects); permission boundaries to prevent privilege escalation; IAM Access Analyzer external access findings; previewing access before saving a policy; archiving intended findings vs. resolving unintended ones; detect → fix → verify from console and CLI |
| 03 – Detection | ⏳ Up next | |
| 04 – Network | Planned | |
| 05 – Terraform | Planned | |
| 06 – Python audit | Planned | |
| 07 – Attack & remediate | Planned | |
| 08 – Capstone | Planned | |

\*Cross-account role with External ID is deferred until the Security account is created.

## Certifications

- AWS Certified Cloud Practitioner
- CompTIA Security+
