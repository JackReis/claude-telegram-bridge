<!-- FLEET-CANON-POINTER:begin -->
> **Fleet Canon & Sovereign Seam (`canon/fleet-canon.md` `canon_version: 5`):**
> - **Fleet Contract (`2026-10-25`):** `~/Vault/okf/fleet/policies/fleet-contract-block.md` · **Spec Spine:** `~/Vault/okf/fleet/policies/INTENTIONS-ROSTER.json` (`ROSTER-SHA256: 17ecf7099f0c...`).
> - **Host-Neutral Paths:** Load `~/.fleet/hosts.env` (`$NOTES_ROOT`, `$VAULT_ROOT`, `$FLEET_HOME`); on Aegis use `/Users/hermes/=notes/bin/superswarm-brief` and `/Users/hermes/Vault/...` (never hardcode `/Users/jack.reis/...`).
> - **`OR-SCRUB-01` & Liveness (`AEGI-681`):** only the deterministic verifier (`hermes-aegis` / `verifier:core`) writes Multica `done` status; every Slack post requires Jack's approval card, except identified agent posts to internal fleet channels such as `#bots` under the blocked-channel exception; never reuse an earlier reachability status—probe the target and layer live in the current run (`verified up (time, origin, method)`, `failed at <named layer> (error class)`, or `unverified (why the probe could not run)`); lead handoffs with the 4 Handoff Carriers (`AEGI-677` + `AEGI-20` co-primary Row #1, `AEGI-68` historical baseline; `<=66K` token ceiling).
<!-- FLEET-CANON-POINTER:end -->

## Change Verification

Before changing code, trace direct callers and imports in source and assess affected behavior. Surface material risks before proceeding. Before committing, inspect the diff for unintended changes and run the relevant normal tests and checks.

GitNexus is optional, only when explicitly requested; it is not an editing or commit prerequisite. Do not run it or reindex automatically.
