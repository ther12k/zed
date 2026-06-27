# v0.5.0-alpha — Sidebar entry-point for Git Graph

**Branch:** `feature/git-graph-sidebar-entrypoint-v0.5`
**Status:** Ready for Pi final review (round 7 sent)
**Base:** `main` @ `0504845118` (v0.4 merge)
**Range:** 9 commits, +438/-43 lines across 6 files

---

## What changed

Phase 5 of the Git Graph UX parity work. Moves the Git Graph entry-point from the
bottom-left status bar to a third tab inside the Source Control panel. The view
itself is unchanged — only the entry-point changes. The bottom-left status bar
entry is removed entirely.

### Entry-point (UI)

| Before (v0.4)                | After (v0.5)                                    |
| ---------------------------- | ----------------------------------------------- |
| Bottom-left status bar icon  | Source Control panel → Git Graph tab (3rd tab)  |
| Floating workspace item      | Inline GitGraph view embedded in the panel tab  |

Tab order in the Source Control panel: **Changes** · **Branches** · **Git Graph**.

### Actions

| Action                       | Status in v0.5                                       |
| ---------------------------- | ---------------------------------------------------- |
| `git_graph::ToggleFocus`     | **Re-bound** — activates the panel tab, not a float |
| `git_graph::Open`            | **Back-compat alias** — still works, opens the same view via the legacy workspace-item path |
| `git::ViewStash` etc.        | Unchanged                                            |

`git_graph::ToggleFocus` has **no default keybinding** in
`assets/keymaps/default-{linux,macos,windows}.json`. Users who want one can
bind it via `keymap::Toggle` in their user keymap. The Action Reference table
in `docs/src/git.md` reflects this.

### Icon

`IconName::GitGraph` + `assets/icons/git_graph.svg` (24x24, currentColor stroke)
were already present from v0.4. v0.5 verifies them in the new tab context and
fixes a focus-stealing bug in the panel tab bar where clicking the Git Graph
tab moved focus to the tab button rather than the GitGraph view body.

---

## User stories (all passing)

| ID      | Title                                                                                  | Commit    | Status      |
| ------- | -------------------------------------------------------------------------------------- | --------- | ----------- |
| US-021  | Move Git Graph entry-point to the left sidebar                                         | `5ebbb72` | ✅ passing  |
| US-022  | Git Graph appears as a tab inside the Source Control panel                             | `1329830` | ✅ passing  |
| US-023  | SVG icon asset for the Git Graph sidebar button                                        | `5c71c5`  | ✅ passing  |
| US-024  | Update `docs/src/git.md` 'Git Graph' section                                           | `1544297` | ✅ passing  |

Source of truth: `tasks/prd-ralph-v3.json`.

---

## Files touched

```
 assets/icons/git_graph.svg     |  23 +++-
 crates/git_ui/src/git_graph.rs |  17 +++
 crates/git_ui/src/git_panel.rs | 279 ++++++++++++++++++++++++++++++++++------
 docs/src/git.md                |  14 ++-
 progress.txt                   |  79 ++++++++++++
 tasks/prd-ralph-v3.json        |  69 ++++++++++
 6 files changed, 438 insertions(+), 43 deletions(-)
```

---

## Validation

| Check                                        | Result |
| -------------------------------------------- | ------ |
| `cargo check -p git_ui`                      | PASS   |
| `cargo check -p zed`                         | PASS (incremental, 27.95s) |
| `npx prettier --check docs/src/`             | PASS   |
| `mdbook build docs/`                         | NOT RUN (preprocessor not on PATH; manual structure check passed) |
| Pi round 1 review (US-021)                   | 1 required fix applied (`2a6ef3ab`) |
| Pi round 2 review (US-021)                   | "Required fixes: None" — flipped |
| Pi round 3 review (US-022 design Q&A)        | 3 design answers (Q1/Q2/Q3) |
| Pi round 4 review (US-022 impl)              | Static-review flip (host overload, 3 retries hung) |
| Pi round 7 review (final v0.5)               | **PENDING** |

---

## Out of scope (deferred to v0.6)

- **Lazy workspace-level persistence** of `git_graph_entity` — full
  Serialize/Deserialize so the GitGraph view survives workspace reload. Pi round
  4 Q2: "OK to defer to v0.6."
- **Sync to active editor's repo** — currently the panel remembers the last repo
  it was opened on. v0.6 may switch to "always show the active editor's repo."
- **Activity Bar (VS Code parity)** — Zed has no Activity Bar. v0.5's "third tab
  in the Source Control panel" is the pragmatic interpretation of the PRD's
  Activity Bar wording. v0.6 may revisit if Zed adds an Activity Bar.

---

## Merge plan

1. Wait for Pi round 7 final verdict.
2. If clean: tag `v0.5.0-alpha` on this branch, open PR to `main`.
3. User merges PR + cuts release tag.

**Do NOT push or merge without explicit user approval** (per project conventions).
