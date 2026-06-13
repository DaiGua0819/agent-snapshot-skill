---
name: agent-snapshot-journal
description: Maintain project-local Markdown snapshots for AI coding sessions, including what changed, why it changed, verification results, current handoff context, and next steps. Use when the user asks to record changes, create a snapshot, preserve context for a future/new conversation, summarize current project memory, or keep an agent handoff journal.
---

# Agent Snapshot Journal

## Overview

Use this skill to keep a durable, project-local memory of AI-assisted work. The goal is to make a future session able to continue from Markdown files when conversation context is missing.

## Default Location

Prefer this layout inside the active project:

```text
docs/agent-snapshots/
  README.md
  handoff/
    CURRENT_CONTEXT.md
  archive/
    YYYY-MM-DD-topic.md
```

If the project already has an equivalent docs or handoff directory, preserve that convention.

## Workflow

1. Inspect current repo state before writing:
   - `git status --short --branch`
   - relevant diffs or recent commits when available
2. Update `handoff/CURRENT_CONTEXT.md` with the current durable memory:
   - project path and stack
   - user goals and constraints
   - current implementation state
   - active uncommitted files
   - verification status
   - next recommended steps
3. Add or update one archive Markdown file for the current phase.
4. Do not create one file per small edit. Group related changes into one phase snapshot.
5. Keep snapshots concise enough to paste into a new conversation, but concrete enough to restart work.

## Snapshot Content

Each phase snapshot should include:

- Context: why this phase existed.
- Changes: grouped modifications.
- For each change:
  - Problem
  - Purpose
  - Files touched
  - Implementation details
  - Verification
  - Status
- Current state.
- Open issues.
- Next steps.

## Handoff Summary Rules

`CURRENT_CONTEXT.md` should be the quickest file to paste into a new session. Include:

- Latest user goals.
- Current architecture decisions.
- Important commands.
- Known environment quirks.
- Expected dirty worktree files.
- What is already committed versus only local.

## What Not To Do

- Do not dump full diffs unless the user asks.
- Do not create a new snapshot for every tiny patch.
- Do not hide failed checks; record them with reason.
- Do not replace project documentation with snapshots. Snapshots are handoff memory, not product docs.
