---
name: finish-card
description: Wraps up work on an Xquad card. Comments what changed and how to test it, with the PR link, and moves the card to the next column (its timer pauses). Use when the person says they finished, completed or delivered an Xquad card or task, such as "done with ABC-3", "I finished APP-7", "close 12", "terminei o XQUAD-12", "pode fechar o 12", "acabei o APP-7".
---

# Finish an Xquad card

## Language

- **Chat:** always reply in the language the person wrote in.
- **Board:** card titles, descriptions and comments, checklists and pages are written in the space's language (the one its existing cards and pages use); if unsure, in the person's language. Never write in English just because this guide is in English.
- **Interface terms** you quote (column names, labels, versions) stay exactly as they appear on the board, untranslated.

Use the Xquad MCP tools. Read the space's own conventions instead of assuming.

## 1. Find the card

- Reference `KEY-NUMBER`. Only the number: use the key that already came up in the conversation or in the project; if there is no way to tell, ask.
- No reference at all: try the current branch (e.g. `fix/app-12-...` → `APP-12`).
- Call `get_card` and `get_board` for the space.

## 2. Gather what changed

- If the conversation is in a git repository, look at the branch's commits against its base (`git log`) and, if the GitHub CLI is available, the PR (`gh pr view --json url,title,state`).
- Also use what was done in this conversation.
- Check the card's description: what it asks for under its tests section or in checklists should show up in the comment.

## 3. Comment on the card

Call `add_comment` with, in plain words and with these headings in the space's language:
- **What changed**: 2 to 5 items, from the point of view of whoever uses it;
- **How to test**: short steps, in order;
- **PR**: the link, if there is one.

If a checklist has items that are done, check them with `update_checklist_item`.

## 4. Move it to the next column

- If the space has a workflow page (check with `list_pages`), follow the column it gives for after development.
- Otherwise, use the column right after the `devColumn` in the board's order (e.g. "In testing", "Em teste").
- Call `move_card`. Leaving the development column pauses the timer.
- Do not move it to the final column (e.g. "Done", "Concluído") unless the person asks: usually someone tests it first.

Finish by saying which column the card went to and the link to the comment or the card.
