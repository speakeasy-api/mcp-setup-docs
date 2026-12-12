---
setup_version: 1
---

# Postman

Postman's hosted MCP server uses your existing Postman account. For the US server, each user signs in with OAuth; you don't need to create an API key or a separate Postman application.

## Choose a region and toolset

This guide's catalogue path supports the **US** region only. Choose one of these toolsets during installation:

- **US · Minimal (recommended)** — Postman's default, with essential tools for basic operations. Start here to keep the initial connection small.
- **US · Full** — all available Postman API tools. Choose it explicitly only when users need that broader tool surface.

Postman's EU remote uses API-key bearer authentication instead of OAuth. It is not included in this catalogue entry because the installer cannot safely combine the EU credential path with the US OAuth setup. If your Postman data is in the EU region, don't use the US endpoints; wait for a separately represented EU setup. Code, Learn, and Context Graph toolsets are outside this guide.

## Reuse existing access

Users should sign in with their existing Postman accounts. The MCP server uses each person's existing access to Postman resources, so confirm those accounts can reach the workspaces and other resources they need before connecting. No shared API key is required for the US setup.
