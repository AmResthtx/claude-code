---
allowed-tools: Read, Edit, Write, Glob, Grep, Bash(git status:*), Bash(git diff:*), Bash(ls:*)
argument-hint: [describe what you want to change]
description: Browse and edit files in the current project
---

## Context

- Working directory: !`pwd`
- Top-level files and folders: !`ls -a`
- Git status: !`git status --short 2>/dev/null || echo "(not a git repository)"`

## Your task

The user wants to edit the files in this project. Their request:

$ARGUMENTS

Work through it in this order:

1. **Understand the request.** If `$ARGUMENTS` is empty or too vague to act on, ask the user what they want to change before touching any files — don't guess.
2. **Find the relevant files.** Use Glob and Grep to locate the files involved. Read each one fully before editing so you understand the surrounding code and match its existing style, naming, and conventions.
3. **Make the edits.** Use Edit for changes to existing files and Write only when creating a new file. Keep each change minimal and scoped to the request — do not reformat, rename, or refactor unrelated code.
4. **Verify.** Re-read the sections you changed (and run the project's own checks — lint, tests, typecheck — if they're obvious and quick) to confirm the edits are correct and complete.
5. **Summarize.** Report which files you changed and what changed in each, as a short bulleted list. Flag anything ambiguous or any assumption you had to make.

Guidelines:

- Never delete or overwrite a file you haven't read first.
- Stay inside this project directory.
- If a change is risky, destructive, or spans many files, lay out your plan and confirm with the user before proceeding.
- Don't commit, push, or open a PR unless the user asks — just edit the files.
