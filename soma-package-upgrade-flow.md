# Soma Package Upgrade Flow

This document describes the pipeline for upgrading pinned elpaca
packages in `~/.emacs.d/`. Packages are installed from GitHub forks
and pinned to specific commit SHAs via `:ref` in the soma init files
under `soma/inits/`. Over time these pins go stale as upstream
repositories receive new commits.

Five CLI programs and one orchestration plan file form a four-stage
pipeline that: syncs forks with upstream, detects stale pins, produces
per-init-file security reviews and upgrade documentation, computes a
dependency-aware upgrade order, and drives the actual upgrade campaign.

From detection onward, the operational unit is the **init file**, not
the individual package. Some init files declare multiple packages;
these are reviewed and upgraded together. (Stage 1 fork checks and
Stage 3 Tier 1 automated work operate per repository.)

## CLI Tools

- soma-init-repo-check -- external ([GitHub](https://github.com/diamond-lizard/soma-init-repo-check)), expected on PATH
- sync-forks -- external ([GitHub](https://github.com/diamond-lizard/sync-forks)), expected on PATH
- find-stale-soma-inits -- external ([GitHub](https://github.com/diamond-lizard/find-stale-soma-inits)), expected on PATH
- soma-inits-upgrades -- external ([GitHub](https://github.com/diamond-lizard/soma-inits-upgrades)), expected on PATH
- soma-upgrade-prerequisites -- external ([GitHub](https://github.com/diamond-lizard/soma-upgrade-prerequisites)), installed as `bin/soma-upgrade-prerequisites.pyz`

## Plan Documents

- **elpaca-package-upgrade-plan.md** -- Stage 4 orchestration procedure (`plan/elpaca-package-upgrade-plan.md`)

## Related Documents

- **This file** -- overview of the entire pipeline and its stages
- **soma-inits-security-review-and-upgrade-plan.md** -- historical predecessor to the soma-inits-upgrades CLI (superseded)

## Execution Order

### Stage 1: Fork Maintenance (pre-upgrade)

 1. soma-init-repo-check -- Scans the Emacs config and queries the GitHub API to find which forks are behind their upstream parents. Outputs JSON with ahead/behind
counts.
 2. sync-forks -- Consumes the JSON from soma-init-repo-check and uses the GitHub merge-upstream API to bring behind-only forks up to date. Forks that are both ahead and behind (diverged) are skipped to avoid overwriting local work. This must run before checking for stale pins, because pinned-ref staleness is only meaningful once forks reflect the latest upstream commits.

### Stage 2: Stale Pin Detection

 1. find-stale-soma-inits -- Scans the config for pinned :ref SHAs and checks whether each is behind the default-branch tip of the repository referenced in the init file. (This is distinct from Stage 1, which checks forks against their upstream parents.) Outputs JSON containing only stale entries. Now that forks are synced (Stage 1), the results are accurate.

### Stage 3: Upgrade Preparation

 1. soma-inits-upgrades -- Consumes the JSON from find-stale-soma-inits. Uses a two-tier processing model: Tier 1 (per-repo) clones each repository, generates diffs between the pinned ref and latest commit, and extracts Emacs Lisp symbols; Tier 2 (per-init-file) pauses for three LLM-assisted review steps (security review, upgrade analysis, upgrade report). All automated per-repo work completes before the interactive LLM steps begin. Output goes to `~/.emacs.d/soma/inits-upgrades/` and includes per-init-file security reviews and upgrade reports, a cross-package dependency graph JSON, a security review summary, and Emacs version conflict reports.
 2. soma-upgrade-prerequisites -- Consumes the dependency graph and upgrade docs from soma-inits-upgrades. Computes a topological upgrade order, assesses risks, and
creates/manages a progress tracker JSON file.

Note: soma-upgrade-prerequisites straddles Stages 3 and 4. Its write-analysis subcommand produces the initial dependency analysis and progress tracker (preparation), while its tracking subcommands (show-tracker, update-status, validate) are used throughout Stage 4 execution. Both uses are orchestrated by `elpaca-package-upgrade-plan.md`.

### Stage 4: Upgrade Execution

elpaca-package-upgrade-plan.md is the master orchestration document for the actual upgrade campaign. It defines 15 phases (0100-1500) covering environment setup,
analysis, per-init-file upgrade cycles (branch, edit, commit, test, merge), rollback procedures, and session resumption. It references soma-upgrade-prerequisites
heavily as its runtime tool for tracking status, cascading blocks, and validating consistency. It's designed to be followed by an LLM or human across multiple
sessions.

## Data Flow Summary

 soma-init-repo-check → (JSON) → sync-forks
 find-stale-soma-inits → (JSON) → soma-inits-upgrades → (docs + dep graph) → soma-upgrade-prerequisites
                                                                                       ↓
                                                                            elpaca-package-upgrade-plan.md
                                                                            (drives the actual upgrades)

The two Stage 1 programs and Stage 2 are independent of each other in terms of code, but logically Stage 1 should complete first so Stage 2 sees up-to-date repos.

## Sample Flow

```bash
# Step 1: Find which forks are behind upstream
#         [automated, ~5 min]
soma-init-repo-check repo-check-YYYY-MM-DD.json

# Step 2: Review the output. If satisfied, sync the forks.
#         [automated, ~2 min]
sync-forks repo-check-YYYY-MM-DD.json

# Step 3: Now that forks are up to date, find stale pinned refs
#         [automated, ~5 min]
find-stale-soma-inits stale-inits-YYYY-MM-DD.json

# Step 4: Review stale-inits-YYYY-MM-DD.json. Then generate security
#         reviews, upgrade analysis, and upgrade docs for each
#         stale init file.
#         [LLM-interactive: pauses 3 times per init file for you to
#          paste a prompt into an LLM and save the response]
soma-inits-upgrades stale-inits-YYYY-MM-DD.json

# Step 5: Give the LLM elpaca-package-upgrade-plan.md and follow
#         its phases. Early phases run soma-upgrade-prerequisites
#         write-analysis to create the dependency analysis and
#         progress tracker. Later phases use its tracking
#         subcommands (show-tracker, update-status, validate)
#         throughout the per-init-file upgrade cycle.
#         [LLM + human interactive, the bulk of the work]
```

