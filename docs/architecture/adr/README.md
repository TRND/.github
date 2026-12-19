# Architecture decision records

An architecture decision record (ADR) records one significant decision: what was decided, why,
and how it is kept. ADRs are the decision of record for this repository. People, agents and
reviewers follow them, and an ADR outranks older notes, plans and chat history.

This is the organization's community health repository, so its ADRs are organization-wide
defaults for every TRND repository. A repository's own ADR may restate one for its scope, never
relax it.

## When to write one

Write an ADR when a decision:

- sets a default that applies across TRND repositories (contribution, review, CI, security or agent tooling);
- sets a rule every contributor or agent must follow;
- is costly to reverse, or will be questioned later.

Small, local choices go in the pull request description instead. A decision that binds only one
repository belongs in that repository's own ADRs.

## How to write one

1. Copy [`0000-template.md`](0000-template.md) to the next free number (see Numbering).
2. Fill in every section. Delete the template's comment block.
3. Open a pull request with only the ADR, or with the change it governs.
4. Add a row to the index below in the same pull request.
5. When the owner accepts it, set the status to Accepted.

## Numbering and file names

- File name: `NNNN-short-kebab-title.md`, four digits, lowercase words joined by hyphens.
- Use the next number not taken on the default branch or by an open pull request. Never reuse a
  number, even for a rejected or withdrawn ADR.
- Name the file after the decision, not the topic: `0001-plugins-skills-and-mcp-live-in-agent-toolkits.md`,
  not `0001-plugins.md`.

## Statuses

| Status                 | Meaning                                                                |
| ---------------------- | ---------------------------------------------------------------------- |
| Proposed               | Written and open for decision. Not binding yet.                        |
| Accepted               | Binding. Follow it.                                                    |
| Superseded by ADR NNNN | Replaced. Follow the newer ADR.                                        |
| Deprecated             | No longer applies, with nothing replacing it. Say why in a dated note. |

## Writing standards

- Plain language and active voice. Canadian English. No em dashes.
- State the decision bluntly. Number the rules if there are several, and write each so a person
  or a CI check can follow it without interpretation.
- Quote the owner's words verbatim when the decision is the owner's.
- Link to issues, pull requests and discussions instead of copying them.
- Keep it short: a reader should get the decision in under two minutes.
- No secrets, credentials, personal data or client names.
- Names follow the one naming rule in
  [Agent-Toolkits ADR 0001](https://github.com/TRND/Agent-Toolkits/blob/main/docs/architecture/adr/0001-no-org-prefix-in-identifiers.md):
  no organization prefix and no `-portal` suffix.

## Changing a decision

- Never edit the decision of an Accepted ADR. Write a new ADR that supersedes or amends it.
- On the old ADR, add one dated status note under the header that links the new one, and set
  its status to Superseded when it is fully replaced.
- Typos, broken links and formatting may be fixed in place.

## Index

| ADR                                                           | Decision                                                         | Status   |
| ------------------------------------------------------------- | ---------------------------------------------------------------- | -------- |
| [0001](0001-plugins-skills-and-mcp-live-in-agent-toolkits.md) | Plugins, skills and MCP servers live only in TRND/Agent-Toolkits | Accepted |
