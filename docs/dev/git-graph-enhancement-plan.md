# Git Graph Enhancement Plan

**Branch:** `feature/git-graph-vscode-like-ux`
**Upstream target:** `zed-industries/zed` `main`
**Reference UX:** VS Code Git Graph extension (no code / assets copied — Zed core only)
**Status:** Phase 1 — architecture documentation, no behavior change

---

## 1. Goals

Bring Zed's native Git Graph closer to the ergonomics developers expect from VS Code Git Graph, without:

- Copying any code, icons, or assets from `vscode-git-graph`.
- Changing the on-disk `git` protocol or the `git` crate's public API.
- Introducing a destructive action (no checkout, reset, rebase, merge, delete-branch, etc.) in Phase 3.

Out of scope (explicit):

- Custom theming of graph colors (defer to `theme::AccentColors` only).
- Multi-repo / monorepo virtual graph.
- Stash node rendering (stashes already live in `git_picker`).
- Webfetch of hosting provider data inside the graph row.

---

## 2. Source map

The entire Git Graph view lives in a **single file**:

| Path | Lines | Role |
|------|-------|------|
| `crates/git_ui/src/git_graph.rs` | 6904 | View, model, render, action wiring, context menu, keymap |

Supporting files (shared, must not regress):

| Path | Role |
|------|------|
| `crates/git/src/repository.rs` | `SearchCommitArgs` (line 778), `search_commits` (trait method, line 1087), `LogSource`, `LogOrder`, `InitialGraphCommitData`, `CommitDiff` |
| `crates/git_ui/src/commit_view.rs` | `OpenAtCommit` consumer (line 1331) — opens a commit detail tab from a SHA |
| `crates/git_ui/src/commit_tooltip.rs` | `CommitTooltip`, `CommitAvatar`, `CommitDetails` |
| `crates/git_ui/src/git_panel.rs` | Dispatches `git_graph::Open` from the Git Panel toolbar (line 5073) |
| `assets/icons/git_graph.svg`, `git_branch.svg`, `git_commit.svg` | Tab/status icons (Zed-original, do not re-export from vscode-git-graph) |

There is **no `git_graph` module directory** — everything is inlined into `git_graph.rs`. New code should follow the project's `.rules` guideline: *"Prefer implementing functionality in existing files unless it is a new logical component."* New types that grow past ~300 lines are candidates to split into a sibling module under `crates/git_ui/src/`.

---

## 3. Public surface

### 3.1 Actions (`actions!(git_graph, [...])` at `git_graph.rs:591`)

| Action | Purpose | Phase |
|--------|---------|-------|
| `Open` | Opens (or focuses) the Git Graph tab | existing |
| `OpenAtCommit { sha }` | Opens Git Graph centered on a SHA (used by `commit_view.rs`) | existing |
| `CopyCommitSha` | Copies full 40-char SHA to clipboard | existing |
| `CopyCommitTag` | Copies a tag (or opens tag submenu) | existing |
| `OpenCommitView` | Opens the selected commit in a `CommitView` tab | existing |
| `FocusSearch` | Focuses the search input | existing |
| `FocusNextTabStop` / `FocusPreviousTabStop` | Tab traversal inside the view | existing |
| `ScrollUp` / `ScrollDown` | Half-page commit navigation | existing |
| `ToggleChangedFilesView` | Flat ↔ tree view of the commit's changed files | existing |
| `CopyCommitShortSha` | Copy the abbreviated SHA (typically 7 chars) | **Phase 3** (new) |
| `CopyCommitSubject` | Copy the first line of the commit message | **Phase 3** (new) |
| `CompareWithSelected` | Diff selected commit against the active "compare-base" commit | **Phase 3** (new) |
| `OpenCommitDiff` | Open the diff for the selected commit in a new tab | **Phase 3** (new) |

### 3.2 Persistent state (`workspace::SerializableItem` at `git_graph.rs:4130`)

- `log_source: LogSource` (variants: `All` | `Branch(SharedString)` | `Sha(Oid)` | `Path(RepoPath)`)
- `log_order: LogOrder` (chronological | topological | …)
- `column_widths: Entity<RedistributableColumnsState>` (resizable column widths)
- `commit_details_split_state: Entity<SplitState>` (left/right pane ratio)

---

## 4. Data flow

```
┌──────────────────┐   load_commits(log_source)   ┌──────────────────┐
│ RepositoryEntry  │ ───────────────────────────► │ git_store        │
│ (project panel)  │                              │ .graph_data()    │
└──────────────────┘                              └────────┬─────────┘
                                                            │ mpsc
                                                            ▼
┌──────────────────┐   search(query)              ┌──────────────────┐
│ Search input     │ ───────────────────────────► │ GraphData        │
│ (in-graph)       │                              │ .commits         │
└──────────────────┘                              │ .lines           │
                                                  │ .lane_states     │
┌──────────────────┐   initial / on select        │ .lane_colors     │
│ LogSource toggle │ ───────────────────────────► │                  │
└──────────────────┘                              └────────┬─────────┘
                                                           │
                                                           ▼
                                                  ┌──────────────────┐
                                                  │ uniform_list +   │
                                                  │ canvas overlay   │
                                                  │ (graph lines +   │
                                                  │  commit dots)    │
                                                  └────────┬─────────┘
                                                           │
                                                           ▼
                                                  ┌──────────────────┐
                                                  │ Commit detail    │
                                                  │ split (right)    │
                                                  └──────────────────┘
```

Key invariants:

- `GraphData` is **rebuild-on-load, not patched** — `invalidate_state` (`git_graph.rs:1346`) clears all lanes, colors, and lines. Any new filter must follow the same lifecycle.
- The search task is **streamed**: `search_commits` returns OIDs over a channel; the UI extends `search_state.matches: IndexSet<Oid>` as they arrive (`git_graph.rs:2073`).
- Lanes are colored by `BranchColor(u8)`, cycled through `theme::AccentColors` (`git_graph.rs:950`). No per-branch name → color map is stored.

---

## 5. Context menu

Built in `deploy_entry_context_menu` (`git_graph.rs:2459`):

| Entry | When shown | Action |
|-------|-----------|--------|
| View Commit | always | `OpenCommitView` |
| Copy SHA | always | `CopyCommitSha` |
| Copy Ref Name | only when right-clicked on a ref badge | inline clipboard write |
| Copy Tag / submenu | when commit has ≥1 tag | `CopyCommitTag` |
| Custom Commands | always (separator + header) | per-task handlers |

Header line shows `Ref {name}` or `Commit {short_sha}`.

**Phase 3 additions** (all behind the "no destructive actions" rule):

1. `Copy Short SHA` — `Oid::display_short()` is already used internally; expose a new action.
2. `Copy Subject` — first line of the commit message (parse via `ParsedCommitMessage`).
3. `Compare with Selected` — gated on a second selected commit; opens a diff tab between them.
4. `Open Commit Diff` — same target as `View Commit` but explicitly names the diff in the tab title; useful as a discoverable alternative to "View Commit" (which opens a `CommitView` with metadata + diff).

---

## 6. Gap analysis vs VS Code Git Graph

| VS Code Git Graph feature | Zed today | Plan |
|---------------------------|-----------|------|
| Branch / tag / remote ref filter checkboxes | none | **Phase 2** |
| Author search | no — `SearchCommitArgs` has only `query` + `case_sensitive` | **Phase 2** (extend `SearchCommitArgs` with `author_contains: Option<SharedString>`, `ref_contains: Option<SharedString>`, `message_contains: Option<SharedString>`) |
| SHA / short-SHA search | partial — `query` is matched against message, but SHA prefix match is not documented | **Phase 2** (add `sha_prefix: Option<SharedString>` and document precedence) |
| Current branch / all branches toggle | `LogSource::All` vs `LogSource::Branch` exist, but no UI switch to flip between them once the graph is open | **Phase 2** (add toolbar toggle that re-issues `load_commits`) |
| Visual grouping of ref badges (local / remote / tag) | rendered as `Chip`s next to subject, no grouping | **Phase 2** (group by category in the row, separate row segments) |
| Copy SHA / short SHA / subject | full SHA only | **Phase 3** |
| Compare with selected commit | not implemented | **Phase 3** |
| Open commit diff | exists as "View Commit" (mixed metadata+diff tab) | **Phase 3** (add explicit "Open Commit Diff") |
| Push / pull / fetch from row | not implemented | **out of scope** (destructive / side-effecting) |
| Checkout branch from row | not implemented | **out of scope** (destructive) |
| Cherry-pick / revert from row | not implemented | **out of scope** (destructive) |

---

## 7. Implementation phases

### Phase 1 — architecture documentation (this document)

- [x] Locate Git Graph source.
- [x] Locate action registration.
- [x] Locate commit list, graph renderer, commit detail panel, ref badges, context menu.
- [x] Write this doc.
- [x] Single commit containing only `docs/dev/git-graph-enhancement-plan.md` (and any ralph scaffolding under `tasks/`, `progress.txt`).

**No Rust code changes in Phase 1.**

### Phase 2 — UX improvements

Small stories, each its own commit, each fits one context window:

- **P2-1** Extend `SearchCommitArgs` with `author_contains`, `ref_contains`, `sha_prefix` (all `Option<SharedString>`). The existing `query` field already covers message search via `git log --grep`; a separate `message_contains` would duplicate it and is intentionally **not** added.
- **P2-2** Update `git::repository::Repository::search_commits` to apply the new filters against the existing matcher:
  - `author_contains` → `git log --author=<pattern>` (combined with `--regexp-ignore-case` when `!case_sensitive`).
  - `ref_contains` → `git log --source` and parse `<sha> <refname>` lines, client-side substring filter on the ref segment.
  - `sha_prefix` → client-side filter on each parsed `Oid`'s hex string (lowercased comparison).
- **P2-3** In `GitGraph`, route each filter input from the search bar to the corresponding `SearchCommitArgs` field. Add a unit test for filter routing (no live `Repository` required).
- **P2-4** Add a "Ref filter" picker to the graph toolbar that lists known local branches, remote branches, and tags from the `GitStore`, with checkboxes. Persist selection in `SerializableItem` state.
- **P2-5** Add a "All branches / current branch" toggle to the toolbar. Toggle triggers `load_commits` with the appropriate `LogSource`. No graph re-render path is changed.
- **P2-6** Group ref badges in the commit row into three visually distinct segments: local branches, remote branches, tags. Color-cue only, no new icons.
- **P2-7** Add unit tests for the filter routing logic (see `crates/git_ui/src/git_graph.rs` — colocated `#[cfg(test)] mod tests`, per project convention).

After Phase 2: `cargo check -p git_ui` + `cargo test -p git_ui` must pass.

### Phase 3 — context menu actions

- **P3-1** Add `CopyCommitShortSha` to the `actions!` block. Add a "Copy Short SHA" entry in `deploy_entry_context_menu` that writes `commit.data.sha.display_short().to_string()`.
- **P3-2** Add `CopyCommitSubject` to the `actions!` block. Add "Copy Subject" that writes the first line of `commit.data.message` (parsed via `ParsedCommitMessage` or first newline split).
- **P3-3** Add a "compare base" concept: a second `selected_entry_idx` (or a `compare_base: Option<Oid>` field). Add `CompareWithSelected` action. In the context menu, when a compare base is set, show "Compare with selected" (diff tab between base and clicked commit); otherwise show it disabled with the helper text "Select a commit with Ctrl/Cmd + click to set compare base".
- **P3-4** Add `OpenCommitDiff` action. Add "Open Commit Diff" entry. Reuse the existing `OpenCommitView` machinery but title the tab `Diff: {short_sha}` (or hand off to a `MultiDiffView` if the commit's file count is large).
- **P3-5** Update `docs/src/git.md` (the user-facing Git page) with a one-paragraph note on the new context menu entries, per the docs preprocessor convention (frontmatter `title` + `description`).

After Phase 3: `cargo check -p git_ui` + `cargo test -p git_ui` must pass.

---

## 8. Testing strategy

Per `.rules` ("prefer implementing functionality in existing files"):

- **Filter routing unit tests** live in `crates/git_ui/src/git_graph.rs` under `#[cfg(test)] mod tests`. Use a fake `GitStore` or a direct unit test on the pure routing function (no GPUI runtime needed).
- **Snapshot tests** for ref badge grouping and context menu entries live alongside the existing render tests if any, or are added as a new `#[gpui::test]` case. Snapshot files go under `crates/git_ui/src/snapshots/` (project convention).
- **Doc test** for `SearchCommitArgs` is unnecessary; it's a plain struct.

Manual QA checklist (not committed):

- [ ] Open Git Graph on `zed` repo: 1000+ commits render in < 1s after first paint.
- [ ] Search by short SHA prefix, author substring, message substring, ref name.
- [ ] Toggle "All / current branch" — graph rebuilds, no crash, scroll position preserved when possible.
- [ ] Right-click on commit row: every Phase 3 entry present, none crash, clipboard contents verified.
- [ ] Switch themes (light / dark / custom) — graph colors remain readable.

---

## 9. Out-of-scope (intentionally not done)

- Destructive row actions (checkout, reset, rebase, cherry-pick, delete branch, delete remote, drop stash).
- Auto-refresh polling — Zed already drives refresh via `RepositoryEvent`.
- Virtualized infinite scroll — current `uniform_list` over `Vec<Rc<CommitEntry>>` is fine up to ~50k commits; revisit if a user reports lag on 200k+ history repos.
- Git LFS, signed commits, commit signing verification — these belong in `git_hosting_providers` and `commit_view`, not the graph.
- Graph layout algorithm changes — `add_commits` and lane coloring are stable; do not touch.

---

## 10. References

- VS Code Git Graph (UX reference only, no code copied): <https://github.com/mhutchie/vscode-git-graph>
- Ralph workflow (used for story tracking, not for spawning Amp): <https://github.com/snarktank/ralph>
- `prd.json` for this work: `tasks/prd.json` (created alongside this doc).
- `progress.txt`: append-only iteration log (per Ralph convention).
