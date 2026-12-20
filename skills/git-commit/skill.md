---
name: git-commit
description: Write atomic git commit messages
---

# Git Commit

Write commit messages that are atomic, imperative, insightful and easy-to-search.

## 1. Read the change

Before anything, run:

- `git status --short`
- `git diff` and `git diff --staged`
- `git log -n 10 --format='%s'` to get context and the repo's existing commit-style.

> [!IMPORTANT]
> Never invent intent! If the diff doesn't make the purpose clear, ask.

## 2. Check atomicity

One commit = one logical intent, one reason to change.

A code change and its tests + docs are one intent. Two unrelated fixes in one file are two separate intents.

If the diff holds more than one intent, stop and propose a split before staging. Present an ordered list of commits, each with:
- the subject line
- the files or hunks it contains
- a one-line reason

Then help stage each group with `git add -p`, `git add <paths>` or `git reset -p`. Do not commit a mixed change just because it is already staged.

## 3. Write the subject

- Start with an imperative verb: Add, Create, Refactor, Rename, Remove, Delete, Extract, Simplify, Scaffold, Document, Test etc.
- Try to make the commit message read like a complete sentence. Well named functions and variables should fit in seamlessly - use backticks to make them stand out.
- If the commit cannot start with a verb and be a proper sentence, use a `verb: <sentence>` structure.
- No trailing period
- Avoid conventional commit prefixes unless the repository already uses it.

| Weak | Better |
| ---- | ------ |
| Fixed the bug | Guard against empty lists |
| Updates to parser | Extract token validation |
| feat: add retry | Retry transient uploads |

## 4. Write the body only when it earns its place

Add a body when the subject cannot carry *why* the change was needed. Skip it for obvious changes.

- Separate subject and body with one blank line.
- Explain why the change was made or what the intent was. Do not restate the diff technicalities.
- Reference past commits, issues, prs or urls when appropriate.

## 5. Commit and verify

Stage only the intended paths.

If the user asked for a suggestion. Just write out the commit message and stop. Do not commit yourself unless explicitly asked.

Confirm the commit with `git show --stat --oneline HEAD` and `git log -1`

Add attribution if the user asks and/or the repository already does. Ask if unsure. It might be a good idea to first suggest the commit message and let the user review it. You can ask for additional context like pr or attribution then.

If a commit hook fails, report it. Do not use `--no-verify` unless asked.


