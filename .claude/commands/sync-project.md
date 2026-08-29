---
allowed-tools: Bash(ctxsync:*), Bash(pipx:*), Bash(pip:*), Bash(cat:*), Bash(ls:*), Read, Edit, Write, Glob, Grep
argument-hint: [optional: files to edit before syncing]
description: Edit local files and sync them up to a claude.ai sidebar Project via ctxsync
---

## Context

- Working directory: !`pwd`
- ctxsync installed: !`ctxsync --help >/dev/null 2>&1 && echo "yes" || echo "NOT INSTALLED"`
- Linked to a project: !`test -d .ctxsync -o -d .claudesync && echo "yes" || echo "no"`
- Ignore file present: !`(test -f .ctxsyncignore || test -f .claudeignore) && echo "yes" || echo "no"`

## Background

claude.ai "Projects" (the ones in the sidebar on the home tab) have **no official
API**. `ctxsync` (formerly ClaudeSync) is an unofficial community tool that pushes files
from this local folder up into a sidebar Project's knowledge base using the user's login
session. It is not affiliated with Anthropic, requires a Claude **Pro or Team** plan, and
should be treated as unofficial and best-effort. `claudesync` is the deprecated old name;
prefer `ctxsync`.

## Your task

The user wants to edit local files and sync them up to their sidebar Project. Optional
edit request:

$ARGUMENTS

Work through it in this order, and **stop to involve the user** at any step that needs
their login or a destructive confirmation — never assume consent.

1. **Check prerequisites.** From the context above:
   - If ctxsync is `NOT INSTALLED`, tell the user to install it (`pipx install ctxsync` is
     cleanest, or `pip install ctxsync`) and to run `ctxsync auth login` themselves — auth
     needs their claude.ai session key (the `sessionKey` cookie) and can't be done for them.
     Then stop and wait.
   - If it's installed but not linked, help them link this folder to the right sidebar
     Project: `ctxsync organization ls` / `ctxsync organization set`, then `ctxsync project
     set` to attach an **existing** Project (or `ctxsync project create` to make a new one).
     Confirm the target Project name with the user first.

2. **Protect secrets.** Before any push, make sure an ignore file exists (gitignore syntax)
   and excludes secrets and junk — at minimum `.env`, credentials, `node_modules/`, build
   artifacts, and anything large. Confirm the exact ignore-file name for the installed
   version with `ctxsync push --help` (historically `.claudeignore`). If it's missing,
   propose one and confirm before writing.

3. **Make the requested local edits** (if `$ARGUMENTS` asked for any). Read files before
   editing; keep changes minimal and in-style. Do not push yet.

4. **Warn before pushing — this is destructive.** `ctxsync push` is a one-way sync: by
   default it **deletes files from the sidebar Project that aren't present locally** (pruning).
   Tell the user exactly which folder will become the source of truth, and confirm before running.

5. **Push:** run `ctxsync push`. If they only want to add without deleting remote files,
   check `ctxsync push --help` for the prune/category flags and use the non-pruning option.

6. **Summarize.** Report what was edited locally and what was pushed. Remind the user that
   changes appear in the Project's knowledge in the app, and that this is an unofficial tool
   that can break if claude.ai changes.

Guidelines:

- Never run `ctxsync auth login` or handle the user's session key for them — direct them to do it.
- Never push without an explicit go-ahead, given the pruning behavior.
- Stay inside this project directory.
