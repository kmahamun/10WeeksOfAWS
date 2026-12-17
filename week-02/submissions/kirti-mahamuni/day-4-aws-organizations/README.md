1. Why is the organization Root different from the AWS root user?
	• The Organization Root is the top-level parent container in the AWS Organizations hierarchy that holds all member accounts and Organizational Units (OUs), whereas the AWS root user is the initial superuser login identity for a single AWS account.
2. Does attaching an SCP allow a user to call an AWS API?
	• No. An SCP is a guardrail that only sets the maximum permission boundary—an IAM identity policy or Identity Center permission set must still explicitly allow the action.
3. What happens when a permission set allows an action but an applicable SCP explicitly denies it?
	• The action is denied. In AWS policy evaluation, an explicit Deny in an SCP always overrides an Allow in a permission set or IAM policy (unless the call is made by the management account, which SCPs do not restrict).
4. Why should normal workloads stay out of the management account?
	• Because SCPs do not apply to the management account, any compromise or misconfiguration in the management account bypasses organizational guardrails and puts billing and organization-wide administration at risk.
5. Which role name indicates an Identity Center session?
	• A role prefixed with AWSReservedSSO_ (such as AWSReservedSSO_CloudAdhar-Admin_...), which AWS STS assumes dynamically when a user signs in through the IAM Identity Center access portal.
