---
setup_version: 1
---

# ModernLoop

Use a ModernLoop account with access to the recruiting data and actions you
need. You do not need to create an app or copy client credentials. Speakeasy
registers the connection automatically, and each person signs in with their
own ModernLoop account.

## Choose an access level

Choose one endpoint during installation:

- **Read-only (recommended)** — allows lookup and list tools for recruiting
  data. It requests read scopes only and cannot create, update, or delete
  ModernLoop data.
- **Write-capable** — includes every read-only tool plus tools that can change
  candidates, applications, jobs, users, interview modules, organization
  settings, and scheduling tasks. It requests both read and write scopes.
  Choose it only when users need those actions and your organization has
  approved the broader access.

The two choices are separate OAuth resources. If you change the endpoint,
users must authorize the new choice. This guide supports exactly these two
catalogue endpoints:

```text
https://api.modernloop.io/mcp/readonly
https://api.modernloop.io/mcp
```

Do not use any other endpoint URL with this guide.

When first prompted after you
[connect your credentials](speakeasy.md#connect-speakeasy-credentials), sign
in to ModernLoop and review the requested access. The **Read-only** choice
requests read scopes. The **Write-capable** choice requests read and write
scopes. If the consent request does not match your selection, cancel and check
the selected endpoint before continuing.
