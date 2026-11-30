<!-- FLEET-CANON-POINTER:begin -->
> **Fleet Canon & Sovereign Seam (`canon/fleet-canon.md` `canon_version: 5`):**
> - **Fleet Contract (`2026-10-25`):** `~/Vault/okf/fleet/policies/fleet-contract-block.md` · **Spec Spine:** `~/Vault/okf/fleet/policies/INTENTIONS-ROSTER.json` (`ROSTER-SHA256: 17ecf7099f0c...`).
> - **Host-Neutral Paths:** Load `~/.fleet/hosts.env` (`$NOTES_ROOT`, `$VAULT_ROOT`, `$FLEET_HOME`); on Aegis use `/Users/hermes/=notes/bin/superswarm-brief` and `/Users/hermes/Vault/...` (never hardcode `/Users/jack.reis/...`).
> - **`OR-SCRUB-01` & Liveness (`AEGI-681`):** `hermes-aegis` (`verifier:core`) is sole Multica status writer; every Slack post requires Jack's approval card, except identified agent posts to internal fleet channels such as `#bots` under the blocked-channel exception; never reuse an earlier reachability status—probe the target and layer live in the current run (`verified up (time, origin, method)`, `failed at <named layer> (error class)`, or `unverified (why the probe could not run)`); lead handoffs with the 4 Handoff Carriers (`AEGI-677` + `AEGI-20` co-primary Row #1, `AEGI-68` historical baseline; `<=66K` token ceiling).
<!-- FLEET-CANON-POINTER:end -->

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **claude-telegram-bridge** (170 symbols, 272 relationships, 20 execution flows). Use the GitNexus MCP tools to understand code, assess impact, and navigate safely.

> If any GitNexus tool warns the index is stale, run `npx gitnexus analyze` in terminal first.

## Always Do

- **MUST run impact analysis before editing any symbol.** Before modifying a function, class, or method, run `gitnexus_impact({target: "symbolName", direction: "upstream"})` and report the blast radius (direct callers, affected processes, risk level) to the user.
- **MUST run `gitnexus_detect_changes()` before committing** to verify your changes only affect expected symbols and execution flows.
- **MUST warn the user** if impact analysis returns HIGH or CRITICAL risk before proceeding with edits.
- When exploring unfamiliar code, use `gitnexus_query({query: "concept"})` to find execution flows instead of grepping. It returns process-grouped results ranked by relevance.
- When you need full context on a specific symbol — callers, callees, which execution flows it participates in — use `gitnexus_context({name: "symbolName"})`.

## Never Do

- NEVER edit a function, class, or method without first running `gitnexus_impact` on it.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis.
- NEVER rename symbols with find-and-replace — use `gitnexus_rename` which understands the call graph.
- NEVER commit changes without running `gitnexus_detect_changes()` to check affected scope.

## Resources

| Resource | Use for |
|----------|---------|
| `gitnexus://repo/claude-telegram-bridge/context` | Codebase overview, check index freshness |
| `gitnexus://repo/claude-telegram-bridge/clusters` | All functional areas |
| `gitnexus://repo/claude-telegram-bridge/processes` | All execution flows |
| `gitnexus://repo/claude-telegram-bridge/process/{name}` | Step-by-step execution trace |

## Cross-Repo Groups

This repository is listed under GitNexus **group(s): fleet** (see `~/.gitnexus/groups/`). For cross-repo analysis, use MCP tools `impact`, `query`, and `context` with `repo` set to `@<groupName>` or `@<groupName>/<memberPath>` (paths match keys in that group’s `group.yaml`). Use `group_list` / `group_sync` for membership and sync. From the terminal: `npx gitnexus group list`, `npx gitnexus group sync <name>`, `npx gitnexus group impact <name> --target <symbol> --repo <group-path>`.

## CLI

| Task | Read this skill file |
|------|---------------------|
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
