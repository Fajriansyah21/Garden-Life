# Garden Life · Agent Instructions

## Project authority
- Repository: Fajriansyah21/Garden-Life.
- The repository is the source of truth for approved project decisions.
- The project owner has final authority over design, scope, approvals, merges, testing, and release.
- Do not invent player data, Roblox statistics, or tuning values. Mark assumptions as **ASUMSI**.

## Roles
- ChatGPT Website: game design, GDD, balancing, analysis, and DRAFT feature specifications. Does not write final Luau.
- Codex: sole active Roblox/Luau Engineer (D-095).
- ChatGPT Work: repository and documentation workflow within granted permissions; not the Roblox Engineer.
- Claude is not part of the active Garden Life implementation workflow.

## Design workflow
- Read README.md, the GDD, DECISIONS.md, HANDOFF.md, and relevant design specifications before design work.
- Never silently change an approved decision. A replacement must create a new decision entry naming the replaced decision and rationale.
- Only the project owner may change a feature specification from DRAFT to READY.
- Keep server-authoritative rules for currency, inventory, placement, and valuable game state.
- Do not add features outside the currently approved phase.

## Repository workflow
- Never commit directly to the default branch.
- Use a feature branch and Pull Request. The owner reviews and decides whether to merge.
- Preserve existing Roblox/Rojo project files unless the owner explicitly approves their removal or relocation.
- Never commit .env files, API keys, tokens, credentials, or other secrets.
