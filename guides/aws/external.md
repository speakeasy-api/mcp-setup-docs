---
setup_version: 1
---

# AWS

Use an AWS account with an existing IAM, IAM Identity Center, or federated identity for each person who connects to the server. Before starting, identify the AWS principal each person uses: an IAM role, IAM user, or IAM Identity Center permission set. Existing IAM permissions and organizational controls continue to determine which AWS actions each person can perform.

### Grant OAuth access {#grant-oauth-access}

AWS requires `signin:AuthorizeOAuth2Access` and `signin:CreateOAuth2Token` for each connecting principal. The AWS managed policy `AWSMCPSignInOAuthAccessPolicy` grants both actions.

For a connecting IAM role or IAM user, ask the **IAM administrator** who manages that identity to:

1. Open the [AWS IAM console](https://console.aws.amazon.com/iam/).
2. In the navigation pane, choose **Policies**.
3. Search for `AWSMCPSignInOAuthAccessPolicy`, then select the radio button beside it.
4. Choose **Actions**, then **Attach**.
5. Select the IAM role or IAM user that the person uses to connect.
6. Choose **Attach policy**.

For other supported sign-in types:

- **IAM Identity Center:** Ask the **IAM Identity Center administrator** who manages the person's AWS account assignment. They must open **IAM Identity Center > Multi-account permissions > Permission sets**, add `AWSMCPSignInOAuthAccessPolicy` to the permission set assigned to that person for the target AWS account, and update the permission set in that account.
- **Third-party federation:** Ask the **IAM administrator** who owns the mapped IAM role to follow the IAM steps above. If the identity provider federates through IAM Identity Center, ask the **IAM Identity Center administrator** instead.
- **Root user:** Use a non-root IAM or IAM Identity Center identity, and ask its corresponding administrator to grant the policy.

<!-- screenshot: IAM Policies with AWSMCPSignInOAuthAccessPolicy selected and the Attach action available -->

After access is granted, [add the server and connect its identity settings](speakeasy.md#add-server-in-speakeasy). Each person signs in with their existing AWS credentials and authorizes access the first time they use the server.
