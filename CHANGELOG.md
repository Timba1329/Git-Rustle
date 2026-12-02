# Changelog

## 0.5.4

- Fix: the app no longer crashes on files with very long lines (for example a minified npm build), which
  could exceed the GPU buffer limit, especially with **Wrap lines** on. Only the visible columns of a line
  are laid out now.
- The file viewer shows the first 2 MB of a bigger file (with a note) instead of refusing it, and shows
  files that are not valid UTF-8.
- Syntax highlighting handles lines up to 20,000 characters and stops after about 0.4 seconds per view.

## 0.5.3

- Fix: the commit window no longer keeps growing wider (or taller) when **Wrap lines** is switched on.
  The same margin is used in the compare and review windows.

## 0.5.2

- Diffs: optional **Wrap lines** (a checkbox next to "Show whitespace") for long lines, in the commit
  details, the commit window and the file viewer.

## 0.5.1

- Graph: commits are listed in date order, so a merged branch stays next to its merge. Repositories
  that merge many branches into several long-lived branches (for example `test` and `develop`) no longer
  get dozens of open lanes side by side.

## 0.5.0

- Session restore (tabs come back), keyboard shortcuts overview (`?`), "What's new" after an update,
  `rustle --commit`, partial clone option.
- Command palette: search commits by message, recent actions first.
- Review mode for a branch (per-file "viewed" checkboxes), rebase preview, merge preview.
- Safety: backups before a hard reset or discard (restore from Repository > Backups), warning for
  secrets and files over 50 MB before committing, force push lists the commits that would be lost.
- Search in code changes (`git log -S`), author and date filters under one "Filters" menu.
- Links: open or copy a link to a commit, branch or file on GitHub/GitLab; ticket links in commit details
  (set a URL in Settings).
- Branch colors, accent color presets and a high contrast option; fetch or prune a single remote.
- Export commits as markdown, text or CSV; commits per week per author in the dashboard.
- Design: status bar with breadcrumb, busy line, quieter filter bar, cards and section headers,
  a consistent text scale, layered colors, toasts with icons, visible hover in menus.

## 0.4.0

- Menu bar (File, Repository, View, Help) with every action and the settings.
- Graph: go to HEAD, jump to a commit by hash, j/k and arrow keys, date and author filters,
  "show only this branch", parents and containing branches in the commit details.
- Branches: compare two branches, preview a merge, delete merged branches (local and remote),
  open a pull request on GitHub/GitLab, undo the last action, stash and re-apply when a checkout
  is blocked by local changes.
- Commits: fold staged changes into an older commit (fixup), guided bisect, export and apply patches,
  ticket prefix from the branch name, stash preview, external merge tool for conflicts.
- Tools: repository dashboard (stale branches, largest files), git hooks manager, tag annotations,
  delete remote tags, stop tracking a file, fetch/pull all open repositories.
- F3 / Shift+F3 jumps between changes in a diff; toasts for results; per-tab status (changes,
  ahead/behind); optional "follow Windows" light/dark theme.
- Commit window: clearer sections, boxed file lists, wider layout.

## 0.3.1

- Commit details: file filter, expand/collapse all folders, folder tree layout fix.
- Commit window: folder tree, status icons instead of letters, "Stash all" and "Stash this file",
  Space to stage/unstage and jump to the next file, arrow keys to move through files, the top
  unstaged file is shown after staging.
- Branches: search box, expand/collapse all folders, create a branch inside a folder from the
  right-click menu.
- Graph: narrower lanes that close gaps, smooth curves, stable color per branch name, the
  checked-out commit is highlighted.

## 0.3.0

- Commit details: all changed files in a folder tree, an "All files" diff, and added/removed line counts
  per file (also in the commit window).
- Branches: pin favourites to the top, main/master first, branches with `/` grouped in folders.
- "Commit & Push" button; the merge message is prefilled and used when continuing a merge.
- Conflict editor: click a side to choose, "theirs + ours", live result per block, previous/next and
  "next unresolved" navigation.
- Icons for push, pull, fetch and refresh; clearer hover highlights and pointer cursors.

## 0.2.0

- Live updates: file watcher for the working tree and refs; "Working changes" row in the graph.
- Per-branch push/publish and fast-forward; hook output and long error details; commit signing (GPG/SSH)
  and "skip hooks".
- Several commits: Ctrl/Shift+click, squash, cherry-pick, revert, compare, drag to reorder unpushed commits.
- Command palette (Ctrl+K); file browser with content search and file viewer; repository settings
  (remotes, git configuration).
- Image diffs, three-way conflict editor, find in diff, whole-file view, visible whitespace and
  whitespace-only change markers.
- Worktrees, submodule actions, Git LFS tracking; lossless handling of non-UTF-8 paths.
- Self-update: daily check against GitHub releases, "Update now" downloads, verifies the checksum,
  replaces the executable and restarts. Can be switched off in Settings.
- Per-branch push/pull badges (ahead/behind, `local`, `gone`) in the sidebar and branch menu.
- Automatic background fetch (default every 5 min, configurable in Settings); non-interactive, so
  it never opens a login prompt.

## 0.1.0

First release.

- Commit graph with search, filters, file history, blame, reflog and commit comparison.
- Staging by file, hunk and line; discard; amend; commit message history.
- Syntax-highlighted unified and side-by-side diffs with intra-line highlighting.
- Branch, tag, stash and submodule management; merge, rebase (also interactive), cherry-pick,
  revert, reset; conflict resolution.
- Fetch, pull (ff-only / merge / rebase), push, force push with lease; cancellable operations.
- Password / passphrase prompts for HTTPS and SSH.
- Tabs, recent repositories, clone and init; drop a folder on the window to open it.
- Dark and light theme, settings, keyboard shortcuts, remembered window geometry.
- Windows packaging: icon, version info, manifest, portable zip and Inno Setup installer.
