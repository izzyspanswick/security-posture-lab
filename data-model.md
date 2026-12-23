# IAM data model (fictional example)

> All names, accounts, owners and numbers in this file are invented.
> Controls and checks come from public CIS and Prowler data.

## 1. Scope
- Product: The product development, source code, build pipelines. A breach here could reach customers through shipped software.
- Sales: Manages customer contracts, customer accounts, customer data. A breach here exposes customer information and contractual details.

| Account | Fake ID | Environment | Attack surface | Owner | Operator |
|---|---|---|---|---|---|
| prod-build | 111111111111 | Production | Product | VP Engineering | Platform team lead | 
| dev-sandbox | 222222222222 | Development | Product | VP Engineering | Developer tools team |
| sales-crm | 333333333333 | Production | Sales | VP Sales Operations | IT systems manager |

## 2. Controls

| Control | KPI | Metric | CIS ID | Prowler check | What gets counted | Pass condition | Threshold | Why this threshold |
|---|---|---|---|---|---|---|---|---|
| Strong authentication | % of authentication requirements met | Root MFA | 2.4 | iam_root_mfa_enabled | Per account (root user) | Root has MFA | 100% | one failure makes account vulnerable to breach if password is stolen, and the fix is quick. |
| Strong authentication | | Console users have MFA | 2.9 | iam_user_mfa_enabled_console_access | Per IAM user with a console password | User has MFA | 100% | one failure is one account a stolen password could open, and the fix is quick. |
| Strong authentication | | Password minimum length | 2.7 | iam_password_policy_minimum_length_14 | Per account (one policy) | Minimum length is 14 or more | 100% | one failure is one account vulnerable to password theft, and the fix is quick. |
| Strong authentication | | Password reuse prevented | 2.8 | iam_password_policy_reuse_24 | Per account (one policy) | Reuse is blocked | 100% | one failure is one account vulnerable to password theft, and the fix is quick. |
| Credential hygiene | % of credentials that are current and safe | Access keys rotated | 2.13 | iam_rotate_access_key_90_days | Per access key | Key is 90 days old or newer | 95% | tolerates keys mid-rotation, but a persistent lag should show up. |
| Credential hygiene | | Unused credentials disabled | 2.11 | iam_user_accesskey_unused, iam_user_console_access_unused | Per credential (key or console password) | No enabled credential has gone unused for 45 days or more | 95% | tolerates employee leave, but persistent lag should show up. |
| Credential hygiene | | No root access key | 2.3 | iam_no_root_access_key | Per account (root user) | Root has no access key | 100% | one failure widens scope of data breach, and the fix is quick |
| Least privilege | % of identities without excess access | No full admin policies | 2.15 | iam_aws_attached_policy_no_administrative_privileges, iam_customer_attached_policy_no_administrative_privileges | Per attached policy | No policy grants full admin | 0 unapproved failures| Harm per failure doesn't shrink as safe policies are added, so a percentage would hide it. A break-glass identity may be approved as an exception, recorded with an approver, compensating controls and an expiry date.|
| Least privilege | | Permissions through groups | 2.14 | iam_policy_attached_only_to_group_or_roles | Per IAM user. % of IAM users with no directly attached or inline policies | User has no policies attached directly | 90% | 90% now, rising to 100% by [date], as a clean-up glide path; any longer-term exception needs an approver and an end date. |

## 3. Measurement record
Each measurement is one row describing one metric in one account at one point in time.

- **metric**: which metric was measured (for example, Console users have MFA)
- **account**: which account it was measured in
- **cloud provider**: AWS, Azure or GCP
- **timestamp**: when the measurement was taken
- **numerator**: how many items passed
- **denominator**: how many items were measured
- **expected_denominator**: how many items an independent inventory says should have been measured (may be unknown)
- **status**: the result (the allowed values are defined in Section 5)
- **data source**: where the measurement came from, such as a Prowler scan

For account-level metrics like 2.7, 2.8, 2.3 and 2.4, the numerator and denominator are 1 of 1 for a pass or 0 of 1 for a fail.

## 4. Invented measurements
## 5. Rules
## 6. Open questions
## 7. Contrast: vendor trust
