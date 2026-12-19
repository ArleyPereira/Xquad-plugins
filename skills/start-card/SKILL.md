---
name: start-card
description: Starts work on an Xquad card. Moves the card to the development column (its timer starts), suggests a branch and summarizes what to do. Use when the person says they are starting, picking up or beginning an Xquad card or task, such as "start card ABC-3", "I'm picking up APP-7", "take 12", "iniciei o XQUAD-12", "pega o 12", "vou começar o APP-7".
---

# Start an Xquad card

## Language

- **Chat:** always reply in the language the person wrote in.
- **Board:** card titles, descriptions and comments, checklists and pages are written in the space's language (the one its existing cards and pages use); if unsure, in the person's language. Never write in English just because this guide is in English.
- **Interface terms** you quote (column names, labels, versions) stay exactly as they appear on the board, untranslated.

Use the Xquad MCP tools. Never make up columns, labels or conventions: read them from the space itself.

## 1. Find the card

- The reference is `KEY-NUMBER` (e.g. `APP-12`). If the person gave only the number, use the space key that already came up in the conversation or in the project (CLAUDE.md, AGENTS.md, branch names). If there is no way to tell, call `list_spaces` and ask which space it is.
- Call `get_card` with the reference. If it does not exist, say so and stop.

## 2. Move it to the development column

- Call `get_board` for the space and read `devColumn` (e.g. "In progress", "Em andamento").
- If the card is not in it yet, call `move_card` to the `devColumn`. This starts the timer of whoever is working on it.
- If it already is, do not move it again: just say the card was already in progress.
- If the space has no `devColumn`, ask which column to move it to.

## 3. Suggest a branch

- If the space has a workflow or conventions page (check with `list_pages`; titles such as "Workflow", "Pull requests", "Labels"), follow what it says about branch names.
- With no written convention, use the card type from its labels: bug → `fix/`, new feature → `feat/`, anything else (improvement, adjustment, documentation) → `chore/`.
- Format: `<prefix>/<lowercase reference>-<short-title-summary>`, e.g. `fix/app-12-google-sign-in`.
- If the conversation is in a git repository, offer to create the branch from the base branch the project uses. Do not create it without the person agreeing, unless they asked for it.

## 4. Summarize what to do

In a few lines:
- the card's goal (from the description);
- open checklist items and subtasks;
- the tests the description asks for, if any;
- what the screenshots and images attached to the card show (open them with `get_attachment`), when they help to understand the task;
- the due date, if any.

Finish by saying the card is in the development column with its timer running, and which branch you suggest.
