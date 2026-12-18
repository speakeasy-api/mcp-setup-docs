---
research_version: 1
slug: aws
researched_at: "2026-12-18T06:17:19Z"
---

# AWS — Research Dossier

## Source ruling

AWS's [Setting up the AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) page is the primary setup source. It identifies the eight supported regional endpoints, Streamable HTTP connection, OAuth option, required IAM access, and first-use browser authorization. AWS's [OAuth 2.1 authentication for AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/oauth-authentication.html) page provides the detailed IAM, identity, authorization, and token behavior. AWS's [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) procedure provides the current Management Console path for attaching an AWS managed policy to an IAM user or role. The IAM Identity Center [View and change a permission set](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtoviewandchangepermissionset.html) and [Create a permission set](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html) procedures establish that Identity Center access is managed through permission sets and that AWS managed policies can be added to them.

The Speakeasy catalogue entry `aws.api/mcp`, version `1.0.0`, establishes the catalogue identity, the same eight fixed endpoints, Streamable HTTP transport, and Dynamic Client Registration (DCR) sign-in path. Live OAuth probes of all eight endpoints confirm regional AWS Sign-in issuers, DCR support, and no advertised Client ID Metadata Document (CIMD) support. `doctrine/speakeasy-setup.md` and `doctrine/ai-control-plane-oauth.md` are authoritative for Speakeasy-side labels and flow.

## Verified findings

### Endpoints and transport

- AWS publishes these Streamable HTTP endpoints: `https://aws-mcp.us-east-1.api.aws/mcp`, `https://aws-mcp.us-west-2.api.aws/mcp`, `https://aws-mcp.ap-southeast-1.api.aws/mcp`, `https://aws-mcp.ap-southeast-2.api.aws/mcp`, `https://aws-mcp.ap-northeast-1.api.aws/mcp`, `https://aws-mcp.eu-central-1.api.aws/mcp`, `https://aws-mcp.eu-west-1.api.aws/mcp`, and `https://aws-mcp.eu-west-2.api.aws/mcp`. [AWS setup documentation; catalogue]
- AWS tells readers to use the endpoint for their preferred Region. Its examples use `us-east-1`. The catalogue offers exactly the same eight endpoints, with no query parameter. [AWS setup documentation; catalogue]
- The AWS MCP Server is a managed remote server. AWS says it can search documentation without authentication, but AWS API calls and other authenticated capabilities use the person's existing IAM credentials. [AWS MCP Server overview]

### AWS account and IAM preparation

- Each connecting person needs an AWS identity. Interactive OAuth supports IAM users, root users, IAM Identity Center users, and identities federated through third-party providers. The guide does not recommend root use. [AWS OAuth documentation]
- The IAM principal must be allowed `signin:AuthorizeOAuth2Access` and `signin:CreateOAuth2Token`. AWS provides the managed policy `AWSMCPSignInOAuthAccessPolicy`, or an administrator can grant the actions with a custom policy. [AWS OAuth documentation]
- AWS documents an exact browser path for IAM users and roles: open the [IAM console](https://console.aws.amazon.com/iam/), choose **Policies**, select the radio button beside `AWSMCPSignInOAuthAccessPolicy`, choose **Actions > Attach**, select the connecting IAM user or role, and choose **Attach policy**. [AWS IAM identity-permissions documentation]
- Identity ownership determines who must complete the grant:
  - For an IAM role or IAM user, route the request to the **IAM administrator** who manages that role or user; that owner can use the documented IAM console path above.
  - For an IAM Identity Center user, route the request to the **IAM Identity Center administrator** who manages the user's assigned permission set. AWS documents **IAM Identity Center > Multi-account permissions > Permission sets** as the path to the permission set, and supports adding AWS managed policies to a custom permission set. The administrator adds `AWSMCPSignInOAuthAccessPolicy` to the permission set used for the target AWS account and updates the permission set there. [AWS Identity Center permission-set documentation]
  - For a third-party federated user, route the request to the **IAM administrator** who owns the mapped IAM role, or to the **IAM Identity Center administrator** if the identity provider federates through Identity Center. The policy must reach the AWS principal used after federation. [AWS OAuth documentation; AWS IAM identity-permissions documentation; AWS Identity Center permission-set documentation]
  - AWS says root users can complete interactive OAuth, but this guide routes setup to an IAM administrator to provide a non-root IAM or Identity Center identity instead. [AWS OAuth documentation]
- OAuth does not increase the person's AWS permissions. Existing IAM policies, service control policies, resource control policies, permission boundaries, and data-perimeter controls continue to govern AWS actions. [AWS OAuth documentation]
- OAuth does not support multi-profile switching within one session. AWS recommends SigV4 for that use case, but the Speakeasy catalogue entry exposes the managed remote OAuth endpoints and DCR sign-in path, so this guide documents OAuth only. [AWS setup documentation; catalogue]

### OAuth discovery and first-use sign-in

- Each regional protected-resource document names the matching regional AWS Sign-in issuer. The complete catalogue mapping is: [Catalogue; endpoint observations]

  | AWS Region | MCP endpoint | AWS Sign-in issuer |
  | --- | --- | --- |
  | US East (N. Virginia), `us-east-1` | `https://aws-mcp.us-east-1.api.aws/mcp` | `https://us-east-1.oauth.signin.aws` |
  | US West (Oregon), `us-west-2` | `https://aws-mcp.us-west-2.api.aws/mcp` | `https://us-west-2.oauth.signin.aws` |
  | Asia Pacific (Singapore), `ap-southeast-1` | `https://aws-mcp.ap-southeast-1.api.aws/mcp` | `https://ap-southeast-1.oauth.signin.aws` |
  | Asia Pacific (Sydney), `ap-southeast-2` | `https://aws-mcp.ap-southeast-2.api.aws/mcp` | `https://ap-southeast-2.oauth.signin.aws` |
  | Asia Pacific (Tokyo), `ap-northeast-1` | `https://aws-mcp.ap-northeast-1.api.aws/mcp` | `https://ap-northeast-1.oauth.signin.aws` |
  | Europe (Frankfurt), `eu-central-1` | `https://aws-mcp.eu-central-1.api.aws/mcp` | `https://eu-central-1.oauth.signin.aws` |
  | Europe (Ireland), `eu-west-1` | `https://aws-mcp.eu-west-1.api.aws/mcp` | `https://eu-west-1.oauth.signin.aws` |
  | Europe (London), `eu-west-2` | `https://aws-mcp.eu-west-2.api.aws/mcp` | `https://eu-west-2.oauth.signin.aws` |

- Each regional authorization-server document advertises an authorization endpoint, token endpoint, registration endpoint, authorization-code and refresh-token grants, and PKCE `S256`. It does not advertise CIMD support or scopes. [Endpoint observations]
- Registration choice: **Dynamic Client Registration (DCR)**. Each issuer advertises a regional `/v1/register` endpoint. Speakeasy can register the client automatically; the operator does not paste a client ID or secret. [Endpoint observations; Speakeasy OAuth doctrine]
- On first tool use, the MCP client opens AWS Sign-in. The person signs in with existing AWS credentials, reviews the consent page, and authorizes access. AWS supports IAM, IAM Identity Center, and federated identities in this interactive authorization-code flow. [AWS OAuth documentation]
- Access tokens last one hour and refresh automatically for up to 12 hours. This is operational context, not a setup step. [AWS OAuth documentation]

### Provider-side setup {#provider-side-setup}

#### Grant OAuth access {#grant-oauth-access}

1. Identify whether each connecting person uses an IAM role, IAM user, IAM Identity Center permission set, or a third-party identity mapped to one of those AWS principals.
2. For an IAM role or IAM user, open the [IAM console](https://console.aws.amazon.com/iam/), choose **Policies**, search for and select the radio button beside `AWSMCPSignInOAuthAccessPolicy`, choose **Actions > Attach**, select the connecting role or user, and choose **Attach policy**.
3. For IAM Identity Center, ask the IAM Identity Center administrator to open **IAM Identity Center > Multi-account permissions > Permission sets**, update the permission set assigned to the person for the target AWS account with the `AWSMCPSignInOAuthAccessPolicy` AWS managed policy, and update that permission set in the target account.
4. For third-party federation, ask the IAM administrator who owns the mapped IAM role to complete step 2, or the IAM Identity Center administrator to complete step 3 when federation uses Identity Center. Use a non-root identity for this connection.

[AWS OAuth documentation; AWS IAM identity-permissions documentation; AWS Identity Center permission-set documentation]

### Speakeasy path

#### Add the server in Speakeasy {#add-server-in-speakeasy}

Use **MCP Gateway > MCP > Add new > From the catalog**, search for `AWS`, and open the AWS entry. Select one of the eight catalogue endpoints for the preferred AWS Region, keep **User identity**, and add it to the project. If identity setup does not finish automatically, use **Finish setup**. [Catalogue; AWS setup documentation; Speakeasy doctrine]

#### Connect your credentials {#connect-speakeasy-credentials}

Automatic setup discovers the endpoint's matching regional AWS Sign-in issuer and **Dynamic Client Registration (DCR)**. There is no client ID, client secret, or scope to enter. For recovery, use **Settings > Sign-in > Credentials**, match the AWS server, regional issuer, and DCR method, and keep or turn on the matching credential. A new credential uses **Each person's own account**, **New from scratch**, DCR, and the issuer for the selected endpoint's Region in the **Issuer URL** field. Leave **Scopes** empty because AWS discovery advertises none. If the completed server remains disabled, use **Settings > General > Availability**, choose **Enabled**, save, and continue if prompted. [Endpoint observations; Speakeasy doctrine; Speakeasy OAuth doctrine]

On first use, each person signs in through AWS Sign-in with the intended AWS identity, reviews consent, and authorizes access. [AWS OAuth documentation]

## Rendered-fact provenance

- `external.md` account and identity prerequisites, IAM permissions, managed-policy name, exact IAM console attachment path, and identity-owner routing: AWS setup, OAuth, IAM identity-permissions, and IAM Identity Center permission-set documentation.
- `speakeasy.md` catalogue identity and endpoint choices: Speakeasy catalogue entry `aws.api/mcp`, version `1.0.0`, plus AWS setup documentation.
- `speakeasy.md` regional issuer, DCR method, absence of client credentials and scopes, and first-use sign-in: endpoint observations, AWS OAuth documentation, and Speakeasy doctrine.
- Speakeasy navigation, identity labels, credential recovery, and disabled-state recovery: `doctrine/speakeasy-setup.md` and `doctrine/ai-control-plane-oauth.md`.

## Sources

1. **AWS setup documentation:** [Setting up the AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html), observed 2026-12-18.
2. **AWS OAuth documentation:** [OAuth 2.1 authentication for AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/oauth-authentication.html), observed 2026-12-18.
3. **AWS IAM identity-permissions documentation:** [Adding and removing IAM identity permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html), observed 2026-12-18.
4. **AWS Identity Center permission-set documentation:** [View and change a permission set](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtoviewandchangepermissionset.html) and [Create a permission set](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html), observed 2026-12-18.
5. **AWS MCP Server overview:** [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html), observed 2026-12-18.
6. **OAuth endpoint observations:** all eight catalogue endpoints and their protected-resource and authorization-server metadata, observed 2026-12-18.
7. **Catalogue:** `aws.api/mcp`, version `1.0.0`, read from the Speakeasy code-driven catalogue on 2026-12-18.
8. **Speakeasy doctrine:** `doctrine/speakeasy-setup.md`, read 2026-12-18.
9. **Speakeasy OAuth doctrine:** `doctrine/ai-control-plane-oauth.md`, read 2026-12-18.

## Research limitations and unverified claims

- No authenticated AWS identity or live Speakeasy environment was available, so IAM policy attachment, browser sign-in, consent, and an authenticated tool call were not exercised.
- OAuth discovery and DCR support were observed for all eight endpoints, but no DCR registration request was submitted.
- The public AWS procedures establish the IAM console attachment path and the Identity Center permission-set ownership path. The exact permission-set name and account assignment are organization-specific and must come from the organization's IAM Identity Center administrator.

## Operator decisions

None.
