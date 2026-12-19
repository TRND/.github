# ADR 0002: Sharing source code with a third party needs the owner's explicit approval

Status: Accepted (owner direction, 2026-12-18).
Requested by: Jacob (GitHub `JacobTRND`), owner of TRND, on 2026-12-18: "push an ADR on all repo of
TRND that requires my personal explicit approval for anything that shares our codebase to third
parties".
Applies to: this repository and every other TRND repository. The same decision is recorded in each
one. The Cloud copy is the reference:
[TRND/Cloud ADR 0118](https://github.com/TRND/Cloud/blob/main/docs/architecture/adr/0118-sharing-source-code-with-a-third-party-needs-owner-approval.md).

## Context

On 2026-12-18 the owner reviewed which outside services could read TRND source code and removed four
GitHub Apps from the organization: GitGuardian, zai-oauth, LangSmith Fleet and Manus Connector.
GitGuardian had also been wired into a TRND Worker that sent pull-request file contents to its API.
None of these had been approved by the owner as a code-sharing decision; each arrived as a tool
choice.

## Decision

1. **Nothing may share TRND source code with a third party without the owner's personal, explicit
   approval for that specific service.** Source code includes repository contents, diffs, pull
   request files, archives, clones, build inputs and indexes or embeddings built from them.
2. This covers, among others:
   - installing or widening a GitHub App, OAuth App or integration that can read repository contents;
   - adding a workflow step, Action, bot, scanner, review service or CI service that uploads code
     or diffs to a service TRND does not run;
   - connecting a repository to an outside indexing, search, AI or analytics service;
   - mirroring, exporting or pushing a repository anywhere outside TRND's GitHub organization and
     TRND-run infrastructure.
3. **Approval** is the owner naming the service and the repositories, in writing (an issue, pull
   request or chat message that is then recorded here or in the App register). An agent's or
   contributor's judgement, a vendor's default, or a broader past approval does not count.
4. **Prefer TRND-run tooling:** TRND's own Workers and runners, and open-source tools run on them,
   need no approval under this ADR because the code stays on TRND infrastructure. Model calls still
   go through the TRND AI Gateway.
5. **Approved for now (owner, 2026-12-18):** the GitHub Apps `chatgpt-codex-connector` (OpenAI),
   `claude` (Anthropic), `cursor` (Cursor), `cloudflare-workers-and-pages` (Cloudflare) and `figma`
   (Figma). The owner may withdraw any of them at any time.
6. Anything found sharing code without approval is switched off first and reported to the owner.

## Consequences

- New integrations that read code wait for the owner's approval before they are installed or wired.
- Reviewers block a pull request that adds an unapproved code-sharing path.
- The list in decision 5 is kept current in TRND/Cloud's App register
  (`docs/operations/github-apps.md`).
