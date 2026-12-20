# Week 2 - Day 4: AWS Organizations, SCPs & IAM Identity Center

## Check Your Understanding

1. **Why is the organization Root different from the AWS root user?**
   - The **Organization Root** is the top-level container in AWS Organizations that holds member accounts and OUs, while the **AWS root user** is the initial superuser login for a single AWS account.

2. **Does attaching an SCP allow a user to call an AWS API?**
   - **No.** An SCP is a guardrail that defines maximum available permissions—an identity policy or permission set must still explicitly allow the action.

3. **What happens when a permission set allows an action but an applicable SCP explicitly denies it?**
   - **The action is denied.** An explicit `Deny` in an SCP always overrides an `Allow` in a permission set for member accounts.

4. **Why should normal workloads stay out of the management account?**
   - SCPs do not restrict the management account, so running workloads there bypasses guardrails and risks organization-wide billing and control.

5. **Which role name indicates an Identity Center session?**
   - A role prefixed with `AWSReservedSSO_` (for example, `AWSReservedSSO_CloudAdhar-Admin_...`).
