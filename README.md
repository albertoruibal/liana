> [!IMPORTANT]
> Development effort has moved to **[Centola](https://github.com/albertoruibal/centola)**, a Rust rewrite of Liana with
> an improved UX. This repository is no longer actively developed.

# Liana

A git GUI: an interactive commit graph with **commit**, **rebase**, **cherry-pick**, and **revert**, integrated
**conflict resolution**, **submodules**, and **worktrees**, plus **push**, **pull**, and **login** for repositories that
already live on your machine. It also reviews open GitLab merge requests and GitHub pull requests with an
OpenAI-compatible model, proposing per-line comments you approve one by one, and can draft commit messages from the
changes you're about to commit. A per-file **Fix with AI** action merges a conflicted file. Clone, fetch, and remote
management are deliberately absent.

> ## Disclaimer
>
> Some git actions (force push, hard reset, branch/tag deletion, rebase, …)
> are **destructive**. Please be sure about what you are doing.

![Liana: commit graph, refs, and detail pane](docs/liana.png)

## Architecture

```
Renderer (lit-free vanilla TS + SVG)                Node
  │  fetch /api/*                                   │
  ├── browser dev ──► Vite dev server (dev.ts)      ┤
  └── Electron ─────► electron/server.ts            ┤
                        (127.0.0.1 loopback)        │
                                                    ▼
                                                    src/api/    ──► spawn `git …`
                                                    ▼
                                                    Your repository (working directory, on-disk refs)
```

The backend is `src/api/`: a transport-agnostic, Node-only package holding every git wrapper and `/api` route behind
`createApi(...).handle(route, method, body)` (`src/api/index.ts`). Git wrappers are split by concern — `exec.ts`,
`repo.ts`, `conflicts.ts`, `submodules.ts`, `diffs.ts`, `rebase.ts`, `branches.ts`, `remotes.ts`, `reset.ts`,
`stash.ts`, `operations.ts` — and re-exported from the barrel. Two thin adapters serve it — the Vite plugin for browser
dev, and a loopback HTTP server for the packaged Electron app. The renderer only ever speaks `fetch('/api/*')`.

- `src/api/index.ts` — Node-only backend entry: JSON route dispatch + repository registry, composing the wrapper
  modules below. Addresses repositories by opaque `x-liana-repo` ids.
- `src/api/*.ts` — git CLI wrappers grouped by functionality (`exec`, `repo`, `conflicts`, `submodules`, `diffs`,
  `rebase`, `branches`, `remotes`, `reset`, `stash`, `operations`).
- `dev.ts` — Vite plugin adapter; runs only under `vite dev`.
- `electron/main.ts` — main process: window, native folder dialog, git-on-PATH.
- `electron/server.ts` — packaged mode: loopback server (UI static files + `/api`).
- `electron/preload.ts` — `contextBridge` surface (`window.liana`).
- `src/git/` — browser-side mirror of the same wrappers (typed contract, kept in sync): a parallel
  `exec`/`repo`/`conflicts`/… split, re-exported from `src/git/index.ts`.
- `src/forge.ts` — the `ReviewForge` interface and shared forge git helpers.
- `src/forges.ts` — forge registry + per-repo selection (`resolveForge`).
- `src/gitlab.ts` / `src/github.ts` — the GitLab and GitHub REST clients.
- `src/layout.ts` — lane assignment (see below). Pure function, no DOM.
- `src/graph.ts` — SVG renderer: lanes as bezier curves, merge commits as rings, branch chips as rounded rects.
- `src/ui/` — renderer entry (`index.ts`) plus one module per feature (tabs, detail, diff/code viewers, conflicts,
  search, settings, review view, …). Cross-feature view state lives in `src/ui/store.ts`; each feature owns an
  `initX()` that binds its own DOM.
- `src/code.ts` — Monaco integration (diff + read-only viewer + editable conflict
  result). Dynamically imported on first use so the editor and its language workers
  stay out of the initial bundle; the UI keeps a hand-rolled HTML fallback for diffs.

### Lane algorithm (src/layout.ts)

Input: commits in `--date-order` (children never before parents). Each commit claims the lane previously reserved for
it, else the lowest free lane. First-parent edges continue straight in the child's lane; second-parent edges curve and
take a reserved or new lane. This is what produces the parallel vertical lanes.

## API

Multiple repositories can be open at once, one per UI tab. Every repo-scoped route requires an `x-liana-repo: <id>`
header naming a repository from `GET /api/repos` or `POST /api/open`; a missing or unknown id returns `400
{error:"Unknown repository"}`. The client sends the active tab's id on every request. Routes without the header are
`/api/repos` and `/api/open` (repo management).

| Route | Method | Body | Effect |
|---|---|---|---|
| `/api/repos` | GET | — | Repositories known to the server: `[{id, path, name}]` |
| `/api/open` | POST | `{path}` | Validate a local repo and register it (idempotent); returns `{id, path, name}` |
| `/api/state` | GET | — | Repo state, commits (date-order, first 500), status |
| `/api/activity` | GET | — | Git commands for this repo: `{running, last, active, history}` (running command, most recent user action, and the last 10 user commands) |
| `/api/commit` | POST | `{message, files[]}` | `git commit` of the listed paths; stages selected files and unstages already-staged files that aren't listed |
| `/api/commit-message` | POST | `{files[], providerId?}` | Draft a commit message for the listed working-tree paths with the active provider (read-only) |
| `/api/rebase` | POST | `{onto}` | Rebase current branch onto a branch or commit hash (409 if dirty) |
| `/api/merge` | POST | `{ref}` | Merge a branch or commit into the checked-out branch (`git merge --no-edit`, 409 if dirty) |
| `/api/rebase-start` | POST | `{onto}` | List commits `onto..HEAD` (oldest first) for an interactive rebase |
| `/api/rebase-execute` | POST | `{onto, items[]}` | Run the generated interactive-rebase todo |
| `/api/cherry-pick` | POST | `{ref, mainline?, record?}` | Cherry-pick a commit; `mainline` = `-m N`, `record` = `-x` (409 if dirty) |
| `/api/revert` | POST | `{ref, mainline?}` | Revert a commit (`git revert --no-edit`); `mainline` = `-m N` (409 if dirty) |
| `/api/commit-diff` | POST | `{hash}` | Changed files of a commit (`CommitFile[]`) for the commit detail pane |
| `/api/commit-file-diff` | POST | `{hash, path, oldPath?}` | Unified diff of one file in a commit (`oldPath` includes a rename source) |
| `/api/worktree-file-diff` | POST | `{path, oldPath?}` | Unified diff of a working-tree file against HEAD (staged + unstaged); untracked files diff against `/dev/null` |
| `/api/file-content` | POST | `{hash?, path, oldPath?}` | Original + modified text of one file (`hash` set → parent vs. commit; omitted → HEAD vs. working tree), for the Monaco diff and viewer. Missing sides are null; binary sides omit text |
| `/api/checkout` | POST | `{branch, remote?}` | Checkout a local branch; with `remote:true`, `branch` is a remote-tracking ref (`origin/feature`) and a local tracking branch is created/reused. A dirty tree is auto-stashed (including untracked files) and re-applied; returns `{stashed, restored, warning}` |
| `/api/branch-create` | POST | `{name, ref}` | Create `ref` and check out a branch (`git checkout -b`) |
| `/api/branch-delete` | POST | `{name, remote?}` | Delete a branch: local `-D`, or `push --delete` when `remote` |
| `/api/branch-rename` | POST | `{name, newName, remote?}` | Rename a local branch (`branch -m`). When `remote`, `name` is `origin/old` and `newName` is the new short name: pushes the new remote branch, deletes the old one, and renames/retargets a matching local branch |
| `/api/tag-create` | POST | `{name, ref}` | Create a lightweight tag at `ref` |
| `/api/tag-delete` | POST | `{name}` | Delete a tag (`git tag -d`) |
| `/api/reset` | POST | `{mode, ref}` | `git reset --soft\|--mixed\|--hard <ref>` on the checked-out branch |
| `/api/stash` | POST | `{message?, includeUntracked?}` | `git stash push` (`-u` when `includeUntracked`); `{stashed:false}` when clean |
| `/api/stash-apply` | POST | `{hash}` | `git stash apply` the stash identified by its WIP commit hash (keeps the entry) |
| `/api/stash-drop` | POST | `{hash}` | `git stash drop` the stash identified by its WIP commit hash |
| `/api/remote-status` | GET | — | Current branch, remotes, upstream, ahead/behind counts, credential helper |
| `/api/push` | POST | `{remote?, branch?, force?}` | Push the current branch; sets upstream with `-u` when it has none. `force` adds `--force-with-lease`. 400 without a remote |
| `/api/pull` | POST | `{remote?, branch?}` | `git pull` (merge); proceeds with local changes, git's error surfaced if they'd be overwritten |
| `/api/remote-test` | POST | `{remote}` | `git ls-remote` the remote to test connectivity/auth |
| `/api/conflicts` | GET | — | Unmerged paths (`git ls-files -u`) + in-progress operation state |
| `/api/conflict-file` | POST | `{path}` | Base / ours / theirs contents plus the working-tree file (conflict markers included) for one conflicted path |
| `/api/conflict-resolve` | POST | `{path, resolution}` | Resolve one path: `ours` / `theirs` (`git checkout --ours/--theirs` + `add`) or `resolved` (`add`) |
| `/api/conflict-save` | POST | `{path, content}` | Write the edited working-tree file (traversal-guarded) and `git add` it |
| `/api/conflict-fix` | POST | `{path, providerId?}` | AI-proposed merged file for one conflicted path (binary/submodule conflicts are rejected) |
| `/api/conflict-apply` | POST | `{path, kind, content}` | Write the **user-approved** AI merge to the working tree and stage it (`kind` = `content`\|`delete`) |
| `/api/conflict-continue` | POST | — | `git <rebase\|merge\|cherry-pick\|revert> --continue` (no editor) |
| `/api/conflict-abort` | POST | — | `git <op> --abort` |
| `/api/conflict-skip` | POST | — | `git <rebase\|cherry-pick\|revert> --skip` (not merge) |
| `/api/submodules` | GET | — | Configured submodules (`.gitmodules`) with their checked-out state |
| `/api/submodule-update` | POST | `{remote?, init?}` | `git submodule update [--init] [--remote]` (network) |
| `/api/submodule-sync` | POST | — | `git submodule sync --recursive` (network) |
| `/api/submodule-add` | POST | `{url, path?, branch?}` | `git submodule add` (network) |
| `/api/submodule-deinit` | POST | `{path, force?}` | `git submodule deinit` (local) |
| `/api/submodule-log` | POST | `{path}` | Read-only history of an initialized submodule |
| `/api/worktrees` | GET | — | Linked working trees (`git worktree list --porcelain`) with their state |
| `/api/worktree-add` | POST | `{path, branch, ref}` | `git worktree add <path> -b <branch> <ref>` (local) |
| `/api/worktree-remove` | POST | `{path, force?}` | `git worktree remove [--force] <path>` (local) |
| `/api/worktree-lock` | POST | `{path, reason?}` | `git worktree lock` (local) |
| `/api/worktree-unlock` | POST | `{path}` | `git worktree unlock` (local) |
| `/api/worktree-move` | POST | `{path, to}` | `git worktree move <path> <to>` (local) |
| `/api/worktree-prune` | POST | — | `git worktree prune` stale records (local) |
| `/api/settings` | GET | — | AI providers, review rules, GitLab/GitHub config (secrets masked to `hasKey`/`hasToken`) |
| `/api/settings` | POST | partial settings | Merge and persist settings; omit a secret to keep the saved one |
| `/api/settings/test-ai` | POST | `{providerId?}` | Send a tiny completion to the OpenAI-compatible endpoint |
| `/api/settings/ai-models` | POST | `{providerId?}` | List the endpoint's models (`/models`, with Ollama `/api/show` for context limits) |
| `/api/settings/test-gitlab` | POST | — | Authenticate against GitLab (`GET /user`) |
| `/api/settings/test-forge` | POST | `{forge?}` | Authenticate against the resolved/explicit forge |
| `/api/forge/mrs` | GET | — | Open merge/pull requests for the repo's resolved forge |
| `/api/forge/mr` | POST | `{iid, fetch?}` | Request metadata, changed files, and diff refs; `fetch` also fetches the head commit |
| `/api/forge/approve` | POST | `{iid}` | Approve a merge/pull request |
| `/api/review/checkout-branch` | POST | `{iid, branch, forge}` | Check out the request's source branch (from the fetched head ref) and hard-reset it to the request head |
| `/api/gitlab/mrs` | GET | — | Deprecated alias for `/api/forge/mrs` forcing GitLab |
| `/api/gitlab/mr` | POST | `{iid, fetch?}` | Deprecated alias for `/api/forge/mr` forcing GitLab |
| `/api/gitlab/approve` | POST | `{iid}` | Deprecated alias for `/api/forge/approve` forcing GitLab |
| `/api/review/generate` | POST | `{iid, providerId?, rule?}` | Start a review job; returns `{job}` |
| `/api/review/generate-commit` | POST | `{hash, providerId?, rule?}` | Start a local-only review of one commit (diffed against its first parent); returns `{job, changes}` |
| `/api/compare` | POST | `{base, head}` | Local changed files between two refs (`base..head`); no fetch |
| `/api/review/generate-compare` | POST | `{base, head, providerId?, rule?}` | Start a local-only review of a branch comparison; returns `{job, changes}` |
| `/api/review-file-content` | POST | `{baseSha, headSha, path, oldPath?}` | Full original/modified file for the review diff (local git objects; no network) |
| `/api/review/status` | POST | `{jobId}` | Job state, agent trace, proposed comments (model log stripped to step metadata) |
| `/api/review/log` | POST | `{jobId, index}` | One model call's full untruncated prompt and response, loaded on demand |
| `/api/review/cancel` | POST | `{jobId}` | Abort a running review (terminal) |
| `/api/review/pause` | POST | `{jobId}` | Pause a running review at the next checkpoint (resumable) |
| `/api/review/resume` | POST | `{jobId}` | Resume a paused or errored review, from memory or from disk |
| `/api/review/sessions` | GET | — | Saved review sessions for the repository, newest first |
| `/api/review/session` | POST | `{sessionId}` | Restore one session's MR, job, trace, and comments |
| `/api/review/session/save` | POST | `{sessionId, comments[]}` | Persist edited comment bodies/statuses |
| `/api/review/session/delete` | POST | `{sessionId}` | Delete a saved session |
| `/api/review/post` | POST | `{iid, comments[], diffRefs, forge?}` | Send approved comments as GitLab discussions / GitHub review comments |

Mutations that git refuses on a dirty tree (`/api/rebase`, `/api/rebase-execute`, `/api/cherry-pick`, `/api/revert`,
`/api/merge`) return HTTP **409** with a human message instead of raw stderr; failed operations keep the graph intact.
Pull is the exception: local changes are allowed through and git's own error is surfaced if they'd be overwritten.
Interactive rebase ships behind `INTERACTIVE_REBASE_ENABLED` in `src/config.ts`.

The toolbar's **Pull** and **Push** buttons sync the checked-out branch: push sets the upstream (`git push -u`) the
first time, pull merges with `git pull`. If a push is rejected as non-fast-forward the UI offers a `--force-with-lease`
retry, and shift-clicking **Push** forces directly. **Settings → Theme** picks the color scheme. Git credentials are
never stored by Liana — they come from git's own credential helper or SSH agent, and git runs with
`GIT_TERMINAL_PROMPT=0` so a missing credential fails fast with git's error instead of hanging. The only secrets Liana
stores are AI, GitLab, and GitHub tokens (see *Code review, AI, GitLab & GitHub* below), kept in a `0600` config file
and overridable by `LIANA_AI_API_KEY` / `LIANA_GITLAB_TOKEN` / `LIANA_GITHUB_TOKEN`.

Right-click a commit to create a branch/tag there, cherry-pick it onto the checked-out branch (opening a small dialog
where a merge commit's mainline parent is chosen and `-x` optionally records the source hash), revert it (`-m N` for a
merge commit), or reset the checked-out branch to it (soft / mixed / hard, confirmed in a dialog); right-click a branch
or tag chip (in the graph or the detail pane) to check it out, merge or rebase the checked-out branch onto it, or delete
it. Double-clicking a branch chip in the graph also checks it out. Checking out a remote-tracking ref creates or reuses
the matching local branch tracking it — no fetch, purely local; if that local branch already exists and has diverged
from the remote tip, the double-click hard-resets it to the remote tip after confirming. Switching branches with local
changes stashes them (including untracked files) and re-applies them afterwards; if they cannot be re-applied the stash
is kept and a warning points at it. Deleting a remote branch runs `git push <remote>
--delete`. Destructive actions (and every other confirmation) use the app's own styled dialogs rather than the
browser's native `confirm()` / `prompt()`.

The toolbar's **Search** button (or `Ctrl+F` / `Cmd+F` / `/`) opens a find panel that filters commits, branches, and
tags case-insensitively. Every whitespace-separated token must match somewhere (AND) across subject, author, hash, and
ref names (local/remote branch, tag, stash). Matching rows are tinted in the graph, the focused result gets a stronger
highlight, and Enter / Shift+Enter (or the arrows) step through matches.

Select a commit to list its changed files; click a file to open its diff in a
full-screen **Monaco** diff editor (read-only, syntax-highlighted, with an inline
or side-by-side layout). A **Unified / Split** toggle switches layouts and the
choice is remembered in `localStorage`. The eye button beside a changed file opens
the file's full contents at that commit in a read-only Monaco viewer. Diffs are
read from the commit via `git show --first-parent`, so merge commits show the
changes they introduce against their mainline parent. If Monaco cannot load, the
dialog falls back to Liana's built-in unified/split HTML renderer.

A slim status bar along the bottom shows the `git` command currently executing for the active tab (with a spinner) and,
when idle, the most recently finished command with its duration or exit code. The backend records every spawned command
per repository, so even commands that don't back a UI action (background state loads) appear there; the UI polls
`/api/activity` (fast while something runs, slowly when idle). Idle, the bar prefers the last user-initiated command
(push, commit, rebase, checkout, stash, reset, …) over the background reads a refresh triggers, so a push isn't buried
by the `git show` that follows it. Clicking the bar opens a popover of the last 10 user-initiated commands (failed ones
in red); clicking an entry copies its command line.

## Run

```bash
npm install
LIANA_REPO=/path/to/repo npm run dev     # open with a repo pre-loaded
# or just `npm run dev` and use "Open repo…" in the UI
```

Open several repositories at once with the **+** tab or **Open repo**; each repo gets its own tab and keeps its own
graph view/selection. Open tabs are remembered in `localStorage` and restored on the next launch (alongside the
`LIANA_REPO` default). Closing a tab never touches the working tree.

Create a demo repo to play with:

```bash
npm run fixture                          # creates ./test-repo
LIANA_REPO=$PWD/test-repo npm run dev
```

### Electron desktop app

```bash
npm run electron:dev                     # Vite + Electron, HMR, "Open repo…" picker
LIANA_REPO=$PWD/test-repo npm run electron:dev
npm run electron:dist:linux              # -> release/*.AppImage, release/*.deb
npm run electron:dist:win                # -> release/*.exe (portable, x64 + arm64)   run on Windows
npm run electron:dist:mac                # -> release/*.zip (universal)               run on macOS
```

`electron:dist` is an alias for `electron:dist:linux`. Windows and macOS artifacts are unsigned
(`mac.identity: null`); macOS Gatekeeper and Windows SmartScreen will warn on first launch. Neither can be produced on
Linux — Windows uses the shipped `node-pty` N-API prebuilds and macOS needs macOS tooling — so
`.github/workflows/build.yml` builds all three on native runners (manually dispatched, or on a `v*` tag) and uploads the
`release/` artifacts.

In dev the Electron window simply loads `http://localhost:5173`, so the Vite plugin still serves `/api`. Packaged builds
start a loopback server on `127.0.0.1` with a fixed preferred port (54262, falling back to nearby ports or an ephemeral
one when taken) that serves the built UI and the same API. The stable origin is what lets the UI's localStorage — open
repository tabs, theme, layout prefs — survive app restarts. API requests carry a per-launch `x-liana-token` header so
other local processes cannot drive git, and the server binds to loopback only. On a GUI launch the app augments `PATH`
with common install locations so it can find `git`.

## Scope: intentionally NOT here

clone / fetch / remote management. Push, pull, login, submodule `init`/`update`/`sync`/`add`, and the AI/GitLab
code-review calls are the only network operations. A conflict during merge, rebase, or cherry-pick is shown in an
integrated resolution panel (see below); git's error text is still surfaced unchanged through the API.

Stash entries appear as synthetic nodes in the graph (one per `git stash list` entry, hanging off the commit they were
created on) labeled `stash@{n}`. The toolbar's **Stash** button saves the current changes (`-u` optional), and a
selected stash can be applied, applied-and-dropped (pop), or dropped from the detail pane or its right-click menu. `git
stash apply` keeps the entry; it is only removed on an explicit pop/drop. Branch switching uses the same mechanism
automatically, including untracked files, and leaves the stash in place if re-applying it conflicts.

## Conflict resolution

When a merge, rebase, cherry-pick, or revert stops on a conflict, the graph shows an operation node above the newest
commit with the operation and its conflict count, linked to the commit it is being applied onto; clicking it opens the
first unresolved path in the manual resolver.
The detail pane shows a banner naming the operation and its **Continue** / **Skip** / **Abort** controls next to the
list of unmerged paths. State is read from git itself —
`git ls-files -u` for the unmerged entries and `git rev-parse --git-path` on
`rebase-merge`/`rebase-apply`/`MERGE_HEAD`/`CHERRY_PICK_HEAD`/`REVERT_HEAD` for
the operation — never inferred, and continue/skip/abort map 1:1 onto git's own
`--continue`/`--skip`/`--abort`. Resolution is **file-level**: **Compare** opens a
three-panel view — the full Ours and Theirs files (from `git show :2:/:3:<path>`)
in the top-left and top-right panes, labelled with the actual branch names where git
records them, and an **editable Result** pane spanning the bottom, seeded from the
working-tree file with its conflict markers intact. All three panes sync vertical
scroll (horizontal scrolling stays independent). The conflict-marker regions in the
side panes are highlighted and clickable; click lines from either side (they are
inserted in the Result in click order, or use **All `<branch>`**) and only that
conflict block is rewritten, leaving context and manual edits alone. **Next /
Previous** scrolls to a conflict and puts the cursor there for manual editing.
Unpicked blocks keep their markers. Edit the Result in Monaco and **Save & mark
resolved** writes the file and stages it with `git add`. The side buttons (named for
the branches) run `git checkout --ours/--theirs` and stage the result. Liana only
ever writes the resolved working-tree file; it never invents a merge or touches git's
own operation state, and git's stderr still comes back through the API unchanged.

**Fix with AI** complements the file-level controls: for one conflicted path it sends the Base / Ours / Theirs stages to
the active OpenAI-compatible provider (the same one Code review uses) and shows the proposed merged file, with a short
explanation, in a review dialog. Nothing is applied automatically — **Apply** writes the approved result to the working
tree and stages it, **Regenerate** asks again. Like the manual Result pane, it stays file-level: apply re-checks the path
is still unmerged, confines it to the repository, and refuses binary and submodule (gitlink) conflicts, for which the UI
hides the button. These are the only two places Liana writes merge content.

## Code review, AI, GitLab & GitHub

**Code review** in the toolbar's ⋯ menu opens a review tab alongside the repository tabs, listing the open merge
requests (GitLab) or pull requests (GitHub) of the active repository. The forge is chosen per repository: an explicit
**Forge** setting wins over `origin` auto-detection (github.com and GitHub Enterprise Server hosts → GitHub; gitlab.com
and the configured GitLab host → GitLab), falling back to GitLab. The GitLab project is derived from `origin` (or set
explicitly in Settings); the GitHub repo (`owner/name`) likewise. **Review with AI** fetches the selected request's
metadata, changed files, and diff refs, then starts a background job that asks an OpenAI-compatible model for per-line
review comments. Selecting a request fetches its head commit into the repository — GitLab via `git fetch --no-tags
<origin> +refs/merge-requests/<iid>/head:refs/liana/mr/<iid>`, GitHub via `+refs/pull/<n>/head:refs/liana/pr/<n>`, each
falling back to fetching the head SHA — so the read-only tools can read it; this writes only objects and the hidden
`refs/liana/mr/<iid>` / `refs/liana/pr/<n>` ref and never moves `HEAD`, the index, or the working tree.

**Single-commit review.** Right-click any commit in the graph and choose **Review commit with AI…** to review just that
commit instead of a request. It opens in the **Compare** tab, whose base/head pickers keep listing every branch, tag,
and remote-tracking ref while pinning the commit and its first parent as the reviewed range. The job reads the
repository at the commit and diffs it against its first parent (a root commit has no base), so it works for unpushed
commits and never needs the network. Proposed comments are **local-only**: the review labels the target as a commit and
hides Post comment / Checkout / Approve, because there is no request to post to. Saved reviews from commits are labelled
`Commit <short-hash>` in the picker.

**Compare.** The ⋯ menu's **Compare** entry opens a tab beside **Code review** (same tab level,
owned by the repository). It picks a base (destination) and head (source) from the repository's local branches,
remote-tracking branches, and tags. It is purely local: refs that are not present are reported (pull first), never
fetched. It compares the two branch tips directly (`base..head`), so the destination-only changes appear as reversals;
that is intentional. The summary shows file count and how far the head is ahead/behind, and the changed-files list shows
each file's full-file unified or split diff (Monaco, like the commit detail viewer, with the patch as a fallback). The
file-list sidebar is drag-resizable, and the diff fills the remaining height. The ↑/↓ arrows step through every
difference, moving to the next/previous file at a file boundary; the same shortcuts work in the full-screen diff window (Ctrl+↑ / Ctrl+↓). Right-click a branch, tag, or commit in the graph and choose **Compare … with current
branch…** to open the same tab. Selecting a request exposes **Compare with target**, which opens the comparison tab
using the request's current destination branch and fetched head SHA. **Review comparison with AI** runs the same agent
against the comparison head; like commit reviews, its comments are **local-only** (no Post / Approve) because there is
no request to publish them to. The **Saved review** picker in each tab lists only that tab's sessions, and saved
comparisons are labelled `Compare base..head`.

Every request, commit, and comparison is split into **Changes** and **Comments** subtabs (each top-level tab remembers
its own subtab). Changes holds the changed-files browser backed by the same diff text the AI review sees; Comments
holds the proposed-comment queue, which can use the full pane height. Both Code review and Compare use this
layout: the diff fills the available screen height, the file-list sidebar is drag-resizable, the full file is shown
when its base/head commits are available locally (Monaco), and the ↑/↓ arrows walk through all differences across
files.

The tab polls the job and shows a live agent trace and a live list of the issues found: the model calls `add_comment` as it works,
and each proposed comment lands in the list as it arrives. Clicking the job's **Batch N/M · Step X** progress line (shown
whenever a review job exists, running or not) opens the **Model log** dialog, a single timeline that
interleaves every model call with the tool calls it made, and loads
each step's exact wire prompt and full response on demand (the tool calls expand too). Each logged call shows its wall-clock
time, token counts, and tokens/second — taken from the endpoint's `usage` when it reports it (`stream_options`
asks for it) and otherwise estimated (`~`), with totals in the dialog subtitle, including the accumulated LLM time
for the whole review (also shown next to each entry in the Saved review picker). It is bound to the repository it was opened on (the repo
tab owns the review panel): switching to another repository hides it (state preserved), and it can be closed with its
tab's ×.

**Pause & resume.** A running review can be paused and continued later: **Pause** aborts the current model call at the
nearest checkpoint, **Resume** re-issues the interrupted step and carries on. Because the checkpoint (the agent
conversation and the batch cursor) is persisted, a review also survives a page reload and a
full server/Electron restart. A **Saved review** picker lists the repository's sessions (newest first, up to 12 per
repository), defaults to none, and can delete one; choosing a saved review restores both its merge/pull request and its
job — so a paused session immediately shows *Review paused — resume to continue* with **Resume** available. Pausing is
not cancellation: cancel is terminal, pause is resumable. The resumed review keeps targeting the MR head SHA it started
on. A session that **failed** is resumable too: **Continue** re-issues the last step from its checkpoint (or re-runs the
current batch from scratch when the failure left no checkpoint), keeping the comments already collected.

The model always runs as a small read-only agent against your repository: before commenting it may call `read_file`,
`list_files`, `search_code`, `git_log`, and `show_commit`, all resolved at
the merge request's **head SHA** (never the local working tree), confined to the repository, and truncated.
`search_code` is ripgrep-like: it takes an extended regex plus optional case-insensitive, whole-word, fixed-string,
context-line, and filenames-only switches. It cannot write to the working tree or index.

Every proposed comment lands in an approval list: edit the body and **Approve** / **Reject** each one (or approve/reject
all). Only approved comments are sent, as line-level discussions (GitLab) or pull-request review comments (GitHub),
falling back to a general note when a line can't be anchored. The request can then be approved from the same tab. Liana
never merges, pushes code, or manages GitLab or GitHub projects.

### Small local models

The review agent talks to the model through **native OpenAI function calling**: it sends the read-only tools as
`tools` and reads tool calls back from `tool_calls`. The endpoint and model **must** support this — llama.cpp, Ollama,
LM Studio, and vLLM do. A model that only emits plain text (no tool calls) cannot drive the agent, and there is no
diff-only fallback: the review refuses to run rather than reason about code it cannot read.

Because small models have small context windows, the review splits the changed files into batches that fit
roughly half the provider's **context window** (a chars/3.5 estimate), leaving the rest as headroom for the agent's
tool results, and prunes old tool results and caps each tool result. When there is
more than one batch, each batch's prompt states which one it is ("batch N of M") and that only the files listed are
under review there, so the model does not wander into changed files handled by another batch. A batch ends **only** on
an explicit `finish_batch` tool call; a turn that ends without one is treated as abrupt (the agent nudges the model back
on track a bounded number of times), and a model that repeats the same tool call for several turns is treated as
looping. Either way the batch is force-ended and the review **pauses at that batch** instead of silently moving on. The
checkpoint is kept, so **Continue** re-enters the same conversation and, when the batch finally finishes, the review
proceeds with the next batch. A batch advances the run only after `finish_batch`: an error or an abrupt/loop end stops
the run at that batch and never starts the next one. The **Model log** (opened from the batch/step progress line) also
offers **Resume from here** on any logged call: after a confirmation, the later steps of that batch are discarded and the agent re-runs the batch from that step
(later batches are kept and, as the run reaches each one, it continues at that batch's last logged step — skipped when it
already finished — and the log stays ordered by batch). Per provider, **Max tokens** and **Result chars** can each
be set to **Unlimited**: the request then omits `max_tokens` (the server's own cap applies, with a quarter of the context
window reserved for output) and tool results are not truncated. Streaming is requested so
the model log fills in live, but an endpoint that ignores it still works: a plain (non-SSE) JSON response is handled.

### AI commit messages

The **Create commit** dialog has a **Generate with AI** button: it sends the diffs of the checked files (plus recent
commit subjects, when enabled) to the active provider and drops the drafted message into the textarea, ready to edit. It
is read-only — the diff is read from the working tree, nothing is staged or written, and regenerating simply overwrites
the draft. The prompt, whether recent subjects are included, and the diff size cap live under **Settings → Commit**.

### Settings & secrets

Settings live in `~/.config/liana/config.json` (`XDG_CONFIG_HOME` honored), written atomically with mode `0600`. The
only secrets Liana stores are the AI API key plus the GitLab and GitHub tokens; the API never returns them to the UI
(only `hasKey` / `hasToken`). `LIANA_AI_API_KEY`, `LIANA_GITLAB_TOKEN`, and `LIANA_GITHUB_TOKEN` override the stored
values at run time. Everything is configured globally, under **Settings → AI providers / Review rules / Git hosting**;
the per-repository project (`group/project`) or GitHub repo (`owner/name`) comes from `origin` unless overridden, and
the **Forge** selector picks `Auto (from origin)`, GitLab, or GitHub. The **Git hosting** tab groups the GitLab and
GitHub connections, each with its own **Test** button.

GitHub auth is a Bearer personal access token: a fine-grained PAT with **Contents: read** and **Pull requests: read and
write**, or a classic PAT with `repo`. The base URL defaults to `https://api.github.com`; for GitHub Enterprise Server
set it to `https://<host>/api/v3`. Comment anchoring maps the review's `newLine`/`oldLine` onto GitHub's `line`/`side`
(`RIGHT`/`LEFT`, with `start_line`/`start_side` for a two-sided range); a stale `commit_id` (after new pushes) or a line
outside the diff degrades the comment to a plain issue comment rather than dropping it.

Paused/active review sessions are persisted separately, under `~/.config/liana/sessions/<id>.json` (`XDG_CONFIG_HOME`
honored), also written atomically with mode `0600` in a `0700` directory. These files hold review content — the MR
diffs, the agent conversation, and proposed comments — but no secrets, and are keyed by
absolute repository path so they survive a server restart. At most 12 are kept per repository; a session left running
by a previous process is marked paused on startup.

## Submodules

The detail pane lists configured submodules (`.gitmodules` + `git submodule status --recursive`) with a state badge — up
to date, new commits, not initialized, or conflicted — and per-entry **History**, **Update**, **Sync URL**, and
**Deinit** actions. **Update** runs `git submodule update --init` (add `--remote` to track the remote branch), **Sync
URL** re-reads URLs from `.gitmodules`; both are network operations that run with `GIT_TERMINAL_PROMPT=0` and store no
credentials. **History** opens the submodule's own `git log` in a read-only dialog. A gitlink change (mode 160000) is
rendered as *"Subproject commit …"* rather than a line diff. Create a repo to try it with `npm run fixture:conflict` (a
conflicted rebase plus a local submodule).

## Worktrees

The detail pane also lists the repository's linked working trees (`git worktree list --porcelain`) with a badge for the
main/current/locked/prunable ones, and per-entry **Open**, **Move**, **Lock**/**Unlock**, **Remove**, and **Prune**
actions. **Open** registers the worktree's path as a normal repository tab, so it gets its own graph and full history
surgery. **Create worktree here…** is offered from a commit's context menu and **Create worktree from &lt;branch&gt;…**
from a branch's; both open a dialog taking the new directory, a new branch name, and the start point. Every operation is
local — `git worktree add/remove/lock/unlock/move/prune`, no network — and **Remove** deletes the working directory,
blocked by uncommitted changes unless forced. Liana never runs worktree commands against a bare repository or rewrites
history to accommodate one.