---
name: writing-setup-guides
description: Write, refresh, revalidate or fix an MCP server setup guide in mcp-setup-docs (guides/<slug>/research.md, meta.yaml, external.md, speakeasy.md) by following the repository doctrine. Use for any ticket or PR asking for a new setup guide, a guide refresh or revalidation, a guide fix, or review feedback on a guide PR.
---

# Writing setup guides

Paths below are relative to the mcp-setup-docs repository root. The doctrine
in `doctrine/` is the authority; this skill only tells you which parts to read
and in what order when you work a guide outside the GitHub factory. Read each
file in full when the step names it. Do not rely on this summary instead.

If you are running inside the GitHub factory (your assignment comes from
`factory/coordinator.md`), do not use this skill: the coordinator's workflow
applies, and it never commits.

One working session plays every role the factory splits across agents:
research, writing, then both reviews. Keep them as separate passes, in order.

## 1. Read the ground rules

Read `doctrine/constitution.md`, `doctrine/shared.md` and
`doctrine/glossary.md`. The invariants (I1 to I8) apply in full, with one
difference for ticket-driven work: you commit, push and open the PR yourself
(step 7). The "never commit or push" rule in `shared.md` is for the GitHub
factory's agents, whose workflow publishes for them.

## 2. Pick the guide

Resolve exactly one provider and a lowercase kebab-case slug. Check
`guides/` first and reuse an existing slug when it is the same server; never
create a duplicate under another name. If the provider or server is
ambiguous, stop and ask rather than guessing.

For an existing guide, read all four files before changing anything. A
refresh reruns research against the current sources; existing files are
input, not proof.

## 3. Research (`research.md`, `meta.yaml`)

Follow `doctrine/roles/technical-research.md`. It also needs:

- `doctrine/speakeasy-setup.md` for the Speakeasy section skeleton the
  Dossier transcludes;
- `doctrine/ai-control-plane-oauth.md` for what the Control Plane's OAuth
  client supports;
- `schema/guide.v1.schema.json` for `meta.yaml`.

Read every link in the ticket (vendor docs, help-centre articles,
announcements, earlier tickets). Cite the public-safe sources you use in the
Dossier's provenance. For internal or sensitive sources, use a bare ticket
ID when safe or a neutral label, plus a sanitised summary. Never put internal
URLs, customer identifiers or other confidential details in committed files
or the PR. A private source does not replace public evidence where the
doctrine requires it.

`mise run probe-mcp-oauth -- <mcp-url>` reports a server's OAuth discovery,
CIMD and DCR support. Every fact needs a documentation locator and an
observed date. Anchors are minted here and nowhere else.

For a revalidation ticket, recheck each source, update observed dates, and
change facts only where the source changed.

Open the vendor's current page for every console path the guide gives (menu,
page, setting) and confirm it on the observed date. Don't carry a path over
from the existing guide, another guide or memory. Vendors move settings, and
a stale path is the usual cause of a step readers can't follow.

When a source contradicts itself or another source (for example a FAQ that
says access is read-only while the same page lists tools that invite users),
record the contradiction in the Dossier and settle the fact from the most
specific evidence: a tool list or API reference beats a summary claim. If you
can't settle it, the Dossier states what is known and the guide must not
claim either side.

## 4. Write (`external.md`, `speakeasy.md`)

Follow `doctrine/roles/writer.md` with the persona in
`doctrine/personas/it-admin.md` unless the task names another. The Dossier
is the fact ceiling: if a fact needed for first connection is missing, go
back to step 3 or record an open question, never fill it in.

When the server has a Speakeasy catalogue entry on a fixed endpoint, or is
getting one in a paired aicp PR, set `speakeasy_add_server: catalog` in
`meta.yaml`, even if Pulse doesn't list it yet. Otherwise the guide falls
back to Custom remote, and an install added that way never records the
catalogue entry or version. Tenanted remotes still use Custom remote. If the
paired aicp work also adds a guided setup wizard, start `speakeasy.md` with a
`## Guided setup (recommended) {#guided-setup}` section before the manual
steps, as `guides/github/speakeasy.md` does, and keep `research.md`
consistent with the install path. Say in the PR that it merges alongside the
aicp entry PR, since it points readers at an entry that doesn't exist until
then.

With a catalogue entry (existing or in a paired aicp PR), the guide offers
exactly the endpoints in the entry's `remotes` and the same sign-in path. Don't
ask readers to choose between endpoints the catalogue doesn't offer. If the
vendor documents more, say which one the catalogue uses. If the guide and
entry disagree, fix the side that's wrong or flag it on both PRs.

When the guide has a Guided setup section, its PR description must link the
paired aicp wizard PR (not just the entry PR) and tell reviewers to merge the
two together, or the wizard PR first. Merged on its own, the guide sends
readers to a wizard that doesn't exist yet, and they land in the generic
manual flow instead.

## 5. Review your own draft

Run both review passes as written, against your own files, and fix what they
find:

- `doctrine/roles/fidelity.md`: inventions, distortions and omissions
  against the Dossier and metadata.
- `doctrine/roles/review.md`: can the persona finish first connection cold,
  using only the guide?

Then check three things the passes can miss: every console path was
confirmed on the current vendor page, every contradiction the Dossier records
is settled or left unclaimed in `external.md` and `speakeasy.md`, and the
endpoints and sign-in path match the catalogue entry.

If you believe a finding is wrong, say so in the PR with a one-line reason
instead of dropping it silently.

## 6. Lint

```bash
mise run lint-guide -- ../guides/<slug>
```

The task runs from `go/`, hence the `../`. Fix every error. Do not edit
`go/generated/`; CI regenerates it after merge.

## 7. Open the PR

Commit only `guides/<slug>/`. Use a conventional title such as
`docs: add <Provider> setup guide` or `docs: refresh <Provider> setup guide`.
In the description, list:

- what changed and the main sources;
- every ticket source, with what it established or why you couldn't read or
  use it. Include only public-safe URLs; use a safe bare ticket ID or a
  neutral label and a sanitised summary or reason for sensitive sources;
- open questions a person must answer (with why public docs could not);
- disputed review findings, if any;
- with a paired aicp PR, a link to it and the URL this guide will publish at,
  `https://www.speakeasy.com/docs/ai-control-plane/guides/<slug>`. The aicp
  entry links that URL, which returns 404 until this PR merges and the docs
  site rebuilds, so the two merge together. Comment `/preview-docs` (see
  `docs/pr-previews.md`) if you can, and put the preview link in both PRs.

When review comments arrive, apply them through the same passes: a fact
change starts in `research.md`, then flows to the setup files.

## Do not

- Edit doctrine, personas, skills, schemas, `factory/` or other guides.
  Note friction in the PR instead; `/tune-pipeline` turns recurring friction
  into doctrine changes.
- Put secret values anywhere.
- Write "Gram" in prose.
- Copy private Pulse catalogue content into the repository.
