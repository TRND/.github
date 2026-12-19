# ADR 0001: Plugins, skills and MCP servers live only in Agent Toolkits

**Date:** 2026-12-18
**Status:** Accepted (owner direction, 2026-12-18)
**Decided by:** the owner
**Applies to:** every TRND repository. This is the organization-wide community health repository, so this record is the organization default; a repository's own ADR may restate it for its scope, never relax it.

## Context

The owner decided on 2026-12-18 that agent plugins, skills and MCP servers have one home, in his words:

> "Technically all Plugins should be inside Agent Toolkits repository so they can be maintained."
> "We don't want to have copies everywhere as it will make it prone to errors and harder to maintain."
> "All MCP too technically (except repo specific files required) should go inside Agent Toolkits as well for easier management and updates."
> "The same applies for Skills."
> "All other repositories should have an ADR that clearly says that any Plugins belongs inside Agent Toolkits."

## Decision

1. **One home.** Plugins, skills and MCP servers are maintained in [TRND/Agent-Toolkits](https://github.com/TRND/Agent-Toolkits) and nowhere else, except a product's own MCP server (decision 7).
2. **Plugins** are anything a coding or chat agent client loads: `.claude-plugin/`, `.codex-plugin/`, `plugin.json`, `marketplace.json`, slash commands, agent definitions, client hooks and rules.
3. **Skills** are every `SKILL.md` with its references, scripts and assets.
4. **MCP** covers MCP servers, client configuration (`.mcp.json` and equivalents), registrations and catalog entries.
5. **No copies.** No copy, fork or restatement of them is kept here; link to Agent Toolkits. A cross-repository rule, such as [no organization prefix in identifiers](https://github.com/TRND/Agent-Toolkits/blob/main/docs/architecture/adr/0001-no-org-prefix-in-identifiers.md), has one canonical page there.
6. **Changes go there.** A new or changed plugin, skill or MCP server is a pull request to Agent Toolkits.
7. **What stays.** In each repository, only repository-specific files required to build, test or run that repository's own product stay. A product's own MCP server code, the MCP surface of that product's API, stays in the product's repository (owner-confirmed, 2026-12-18); its client configuration and catalog entry live in Agent Toolkits. Pinned third-party and vendored source stays as provenance. When in doubt, it moves.
8. **Moving existing copies.** Existing copies move in one pass. Each removal needs the owner's explicit approval for that removal; this record moves and deletes nothing.

## Consequences

Every TRND repository other than Agent Toolkits keeps no plugin, skill or MCP server of its own beyond what decision 7 allows.

In this repository a search of the tracked files on 2026-12-18 found no `.claude-plugin/`, `.codex-plugin/`, `plugin.json`, `marketplace.json`, `SKILL.md`, `.mcp.json`, `.cursor/`, `.agents/`, agent `commands/` or MCP server directory: **none found** to move. `workflow-templates/` holds GitHub Actions templates, not agent tooling.

## Related

- TRND/Cloud [ADR 0107](https://github.com/TRND/Cloud/blob/main/docs/architecture/adr/0107-plugins-skills-and-mcp-live-in-agent-toolkits.md), the same decision for Cloud.
