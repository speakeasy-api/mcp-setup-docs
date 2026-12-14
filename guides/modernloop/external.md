---
setup_version: 1
---

# ModernLoop

Use a ModernLoop account with access to the recruiting data you need. This
setup uses ModernLoop's read-only endpoint, which requests read access to
applications, activities, audit logs, candidates, users, interview modules,
interviews, jobs, organization details, schedules, tasks, and templates.
ModernLoop still limits results to what your account can access.

> **Do not substitute `https://api.modernloop.io/mcp`.** That separate
> endpoint also requests write access to applications, candidates, users,
> interview modules, jobs, organization details, and scheduling. The catalog
> setup in this guide supports only the read-only endpoint. Have your security
> owner review a separate custom-server setup if your organization needs
> write-capable tools.

You do not need to create an app or copy client credentials. Speakeasy
registers the connection automatically. When first prompted after you
[connect your credentials](speakeasy.md#connect-speakeasy-credentials), sign
in to ModernLoop, review the requested read-only access, and follow
ModernLoop's on-screen consent prompts.
