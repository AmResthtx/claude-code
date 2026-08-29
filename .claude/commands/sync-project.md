---
allowed-tools: Bash(claudesync:*), Bash(pipx:*), Bash(pip:*), Bash(cat:*), Bash(ls:*), Read, Edit, Write, Glob, Grep
argument-hint: [optional: files to edit before syncing]
description: Edit local files and sync them up to a claude.ai sidebar Project via ClaudeSync
---

## Context

- Working directory: !`pwd`
- ClaudeSync installed: !`claudesync --version 2>/dev/null || echo "NOT INSTALLED"`
- Linked to a project: !`test -d .claudesync && echo "yes (.claudesync present)" || echo "no"`
- .claudeignore present: !`test -f .claudeignore && echo "yes" || echo "no"`

## Background

claude.ai "Projects" (the ones in the sidebar on the home tab) have **no official
API**. ClaudeSync is an unofficial community tool that pushes files from this local
folder up into a sidebar Project's knowledge base using the user's login session.
It requires a Claude **Pro or Team** plan. Treat it as unofficial and best-effort.

## Your task

The user wants to edit local files and sync them up to their sidebar Project. Optional
edit request:

$ARGUMENTS

Work through it in this order, and **stop to involve the user** at any step that needs
their login or a destructive confirmation — never assume consent.

1. **Check prerequisites.** From the context above:
   - If ClaudeSync is `NOT INSTALLED`, tell the user to install it (`pipx install claudesync`
     is cleanest) and to run `claudesync auth login` themselves — auth needs their claude.ai
     session key and can't be done for them. Then stop and wait.
   - If it's installed but not linked (`.claudesync` absent), help them link this folder to
     the right sidebar Project: `claudesync organization ls` / `claudesync organization set`,
     then `claudesync project set` to attach an **existing** Project (or `claudesync project
     create` to make a new one). Confirm the target Project name with the user first.

2. **Protect secrets.** Before any push, make sure a `.claudeignore` exists (gitignore
   syntax) and excludes secrets and junk — at minimum `.env`, credentials, `node_modules/`,
   build artifacts, and anything large. If it's missing, propose one and confirm before writing.

3. **Make the requested local edits** (if `$ARGUMENTS` asked for any). Read files before
   editing; keep changes minimal and in-style. Do not push yet.

4. **Warn before pushing — this is destructive.** `claudesync push` is a one-way sync: by
   default it **deletes files from the sidebar Project that aren't present locally** (pruning).
   Tell the user exactly which folder will become the source of truth, and confirm before running.

5. **Push:** run `claudesync push`. If they only want to add without deleting remote files,
   check `claudesync push --help` for the prune/category flags and use the non-pruning option.

6. **Summarize.** Report what was edited locally and what was pushed. Remind the user that
   changes appear in the Project's knowledge in the app, and that this is an unofficial tool
   that can break if claude.ai changes.

Guidelines:

- Never run `claudesync auth login` or handle the user's session key for them — direct them to do it.
- Never push without an explicit go-ahead, given the pruning behavior.
- Stay inside this project directory.
