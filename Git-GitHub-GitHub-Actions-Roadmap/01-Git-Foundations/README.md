# 01 — Git foundations | Git की बुनियाद

> **Prerequisite:** Module 00; a terminal and a disposable local repository.
>
> **Learning flow:** model → lifecycle → collaboration → recovery → history.

## 1. Version control: the underlying idea

Version control records changes over time so a person or team can compare, reproduce, review, and recover work. A version control system (VCS) coordinates versions; it does not replace backups, access control, testing, or release governance.

| Model | Where history/coordination lives | Strengths | Trade-offs |
|---|---|---|---|
| Centralized VCS (for example, traditional SVN usage) | A central server is the primary history source | Straightforward central permissions and workflow | Network/server availability often gates history operations |
| Distributed VCS (Git) | Each clone has substantial repository history and can create commits locally | Offline commits, flexible branches, fast local inspection | More concepts around syncing divergent histories and protecting shared refs |

Git is the version-control tool. GitHub hosts Git repositories and adds collaboration/governance features; it is not required to use Git.

## 2. Git’s core model

```text
Working tree --git add--> Index/staging area --git commit--> Local object database
     |                         |                                  |
   edit files              review snapshot                  branch refs + history
                                                                    |
                                            fetch/pull ←→ push      |
                                                       Remote-tracking refs / remote
```

- **Repository:** object database plus refs/configuration, commonly stored in `.git/`.
- **Working tree:** checked-out files you edit.
- **Index / staging area:** proposed content for the next commit; lets you commit a coherent subset.
- **Commit:** immutable snapshot reference with parent(s), author/committer metadata, message, and tree. Hashes identify objects; do not treat a hash as a human-readable description.
- **Branch:** movable ref naming a line of work; a branch is not a full copy of every file.
- **HEAD:** what the current checkout points to, usually a branch ref; detached HEAD points directly to a commit.
- **Remote:** named connection/configuration to another repository, often `origin`. A remote-tracking ref such as `origin/main` is your last fetched view, not a live network pointer.

### Change lifecycle

```text
edit → inspect status/diff → stage selected changes → inspect staged diff
     → commit locally → fetch remote updates → integrate/review → push
     → open PR → checks/review → merge by team policy
```

`git status` is the checkpoint between actions. `git diff` shows unstaged edits; `git diff --cached` (or `--staged`) shows staged edits.

## 3. Setup, identity, authentication, and ignore rules

```bash
git config --show-origin --get-regexp 'user\.(name|email)|init\.defaultBranch'
git config --global user.name "Example Learner"
git config --global user.email "learner@example.invalid"
git config --global init.defaultBranch main
```

Git configuration may be system-, user-, repository-, or command-scoped; narrower scope can override broader values. `user.name` and `user.email` are commit metadata, **not authentication**.

**[GitHub] Authentication:** HTTPS uses a credential manager or supported token flow; do not embed a token in a remote URL. SSH uses a key pair and agent; keep the private key private and register only the public key. Prefer organization-approved SSO, short-lived credentials, and least privilege. Verify the remote with `git remote -v` and never paste credential-bearing output into a ticket or public log.

`.gitignore` prevents matching *untracked* files from being staged by normal add operations. It does not erase a file already tracked or remove a secret from history. If a secret was committed, revoke/rotate it first, notify owners, then follow the organization’s history-remediation process.

```gitignore
.env
.env.*
!.env.example
*.log
build/
```

The safe `.env.example` contains placeholders only, never real values.

## 4. Essential commands and examples

```bash
git init
git clone https://github.com/demo-org/sample-repo.git
git status --short --branch
git add README.md                 # stage selected path
git diff --cached                 # inspect proposed commit
git commit -m "docs: clarify setup"
git branch --list
git switch -c docs/setup-guide
git remote -v
git show --stat --oneline HEAD
```

Clone URL above is a fictional example; use an authorized repository. `git switch` is for switching/creating branches; `git restore` is for restoring file content. Older `checkout` combines responsibilities, so prefer the clearer commands for new learning.

### Fetch vs pull vs push

| Command | Network direction | Primary effect | Example / safe check |
|---|---|---|---|
| `git fetch origin` | remote → local metadata | Updates remote-tracking refs and downloads objects; does not merge into the current branch | Then inspect `git log --oneline --graph HEAD..origin/main` |
| `git pull --ff-only origin main` | remote → current branch | Fetches, then integrates; `--ff-only` refuses a divergent merge | Use when you want to update the current branch only if it can fast-forward |
| `git push -u origin feature/x` | local → remote | Publishes commits/branch, subject to server policy | Review `git status` and `git log origin/main..HEAD` first |

`pull` is broadly fetch plus integration; integration behavior depends on Git config/options (merge or rebase). Fetch first when you need to inspect remote changes. Push does not mean “merge the PR”; host-side policy may require review and checks.

## 5. Branching strategies

| Strategy | Good fit | Trade-off / caution |
|---|---|---|
| Short-lived feature branches + PRs | Most teams; reviewable, isolated changes | Requires review/check discipline; long branches drift |
| Trunk-based development | Frequent small changes, strong automated tests, feature flags | Requires reliable CI and careful rollout controls |
| Release branches | Multiple supported release lines or stabilization windows | Backports and duplicated maintenance must be managed |
| Gitflow-style long-lived branches | Teams with explicit release/hotfix phases | Can increase merge overhead; do not adopt by habit |

Choose based on release cadence, risk, test speed, and team capability. Keep branches small; use descriptive names such as `fix/timeout-handling`. Protect shared branches on the hosting platform.

## 6. Merge, rebase, stash, cherry-pick

- **Merge** combines histories, usually preserving a merge commit unless fast-forwarded. Good when preserving branch topology is valuable.
- **Rebase** replays commits on a new base, creating new commit identities. It can make private branch history linear; **do not rewrite commits other people may already depend on** without coordination.
- **Stash** shelves local changes temporarily. `git stash push -m "wip: lab"` then `git stash list`, `git stash apply` (keeps stash), or `git stash pop` (applies and removes on success). Stash is not a durable backup and can conflict.
- **Cherry-pick** applies selected commit changes to the current branch as new commit(s). Use for a targeted fix/backport; review dependencies and avoid duplicating changes later.

```bash
git fetch origin
git switch feature/example
git merge origin/main
# Or, for your private feature branch only:
git rebase origin/main
```

## 7. Conflicts: cause, resolution, prevention

A conflict occurs when Git cannot safely combine overlapping changes, such as both sides editing the same lines or rename/delete interactions. A conflict is a request for human interpretation, not a data-loss error.

**Workflow:** save/commit or stash unrelated work → read `git status` → open each conflicted file → understand both sides and intended behavior → edit markers out → run focused tests → stage resolved files → complete merge/rebase as instructed → inspect final diff and history. Abort with `git merge --abort` or `git rebase --abort` only when appropriate and after checking local work.

Prevent/reduce: smaller PRs, frequent fetch/integration, clear ownership, communication, avoid unnecessary generated-file edits, and tests for merged behavior. Never blindly choose “ours” or “theirs” without understanding the change.

## 8. Safe undo and recovery

First inspect `git status`, `git diff`, `git diff --cached`, and recent history. These operations have different effects:

| Tool | Purpose | Risk and safe use |
|---|---|---|
| `git restore path` | Discard unstaged working-tree edits for a path | Destructive to those edits; inspect diff first |
| `git restore --staged path` | Unstage while keeping working-tree content | Usually safe; verify status |
| `git reset --soft HEAD~1` | Move current branch ref; keep changes staged | Rewrites local branch position; avoid on shared/published history |
| `git reset --mixed HEAD~1` | Move ref; keep edits unstaged (default mode) | Same history caution; inspect status |
| `git reset --hard <ref>` | Move ref and overwrite index/working tree | High data-loss risk; use only in a disposable repo after verifying exact ref |
| `git revert <commit>` | Add a new commit that reverses a prior change | Preferred for published/shared history; may itself conflict |
| `git stash` | Temporarily save working changes | Not a substitute for a commit/backup |

**Rule of thumb:** private, unshared commit correction may use reset/rebase; published history usually needs revert. If work seems lost, stop writing to the repository, inspect `git reflog`, and recover to a new branch before cleanup.

`git reflog` records recent local ref/HEAD movements and can locate an earlier commit:

```bash
git reflog --date=local
git switch -c recovery/inspect <candidate-hash>
```

Reflog is local and expires; it is not a remote backup or security audit log.

## 9. Tags, releases, and history investigation

- **Lightweight tag:** simple named ref to a commit, e.g. `git tag v1.2.0`.
- **Annotated tag:** tag object with tagger, date, and message, often preferred for releases: `git tag -a v1.2.0 -m "Release 1.2.0"`.
- Publish explicitly with `git push origin v1.2.0` or `git push origin --tags` only when intended. A GitHub Release is a hosting-platform release page/asset workflow; it is not the Git tag itself.

Useful inspection:

```bash
git log --oneline --graph --decorate --all
git show <commit>
git diff <base>...<head>
git blame -L 20,40 -- README.md
git bisect start
```

`git bisect` then alternates `git bisect good <known-good>` and `git bisect bad <known-bad>` while you test a reproducible regression; finish with `git bisect reset`. Blame identifies the commit that last changed lines, not necessarily the person responsible for a bug.

## 🧪 Hands-on labs

1. **Lifecycle:** create two files, stage one, inspect both diffs, commit, and compare `git log` with `git status`.
2. **Branches:** create a topic branch, make a small change, merge it into the practice branch. Repeat using rebase in a separate disposable clone.
3. **Remote simulation:** create a second local clone of the lab, make a commit there, fetch from the first clone, inspect `origin/<branch>`, then integrate. No hosted account is needed.
4. **Conflict:** edit the same line differently in two branches, merge, resolve intentionally, and run a test.
5. **Recovery:** on a throwaway branch, make a commit and revert it; separately create an unshared commit and inspect reset modes. Do not use `--hard` outside disposable data.
6. **History:** use `show`, `diff`, `blame`, and `bisect` to identify a deliberately introduced change.

## 🛠️ Troubleshooting

| Symptom | First checks |
|---|---|
| `Please tell me who you are` | Check `git config --show-origin --get-regexp user`; configure intended identity at correct scope |
| Push rejected / non-fast-forward | Fetch, inspect remote changes and branch divergence; integrate via team policy—do not force-push shared branch |
| File absent from status | Check path, `.gitignore`, and whether it is already tracked |
| Authentication denied | Verify remote protocol, account/SSO authorization, SSH agent/public key or approved credential manager; never paste secret values |
| Conflict after pull/rebase | Read status and conflict context; resolve both intended changes and run tests before completion |
| “Detached HEAD” | Identify current commit; create/switch to a branch before making work you want to keep |
| Lost local commit | Stop cleanup; inspect reflog and create a recovery branch at a candidate commit |

## 🧠 Review questions

1. What does staging let you do that a direct “save all modified files” model would not?
2. Explain `fetch`, `pull`, and `push` without saying only “download/upload.”
3. Why is rebase usually safer on private work than on a shared branch?
4. When is `revert` safer than `reset`?
5. What can and cannot be recovered from reflog?
6. Why does adding a filename to `.gitignore` not remove an already tracked secret?
