---
name: create-card
description: Creates a card in Xquad. Writes the title and a description with problem, solution and tests, and sets labels, version and assignee following the space's conventions. Use when the person asks to create, open or log a card, task, bug or improvement in Xquad, such as "create a card for the login error", "open a task in APP to...", "log this as a bug on the board", "cria um card para o erro do login", "abre uma tarefa no APP para...", "anota isso como bug no quadro".
---

# Create an Xquad card

## Language

- **Chat:** always reply in the language the person wrote in.
- **Board:** card titles, descriptions and comments, checklists and pages are written in the space's language (the one its existing cards and pages use); if unsure, in the person's language. Never write in English just because this guide is in English.
- **Interface terms** you quote (column names, labels, versions) stay exactly as they appear on the board, untranslated.

Use the Xquad MCP tools. Conventions belong to the space: read them before creating.

## 1. Understand the space

- Find the space from the conversation or the project. If unsure, `list_spaces` and ask.
- `get_board`: available columns, labels, members and versions.
- `list_pages`: if there is a page about labels, workflow or how to write cards, read it with `get_page` and follow it.

## 2. Write the card

- **Title**: short and specific, in the space's language. It states the outcome, not the process (e.g. "Google sign-in fails on Safari").
- **Description** in markdown, with only the sections that make sense, and their headings in the space's language (e.g. `## Problem` or `## Problema`):
  - problem: what happens today or what is missing, and for whom;
  - solution: what to do, as items;
  - tests: how to know it is done.
- Do not make up details the person did not give. If something essential is missing (what the problem is, for example), ask first.

## 3. Create and complete

1. `create_card` with space, column, title and description. Column: the one the person names; otherwise the board's first intake column (e.g. "Backlog", "To do"). Creating it straight in the development column starts the timer, so only do that if the person says they are starting now.
2. `set_card_labels`: follow the labels page, if there is one (e.g. one type label and the area labels). With no page, use only labels that already exist on the board and clearly apply. Do not create new labels unless the person asks.
3. `set_card_versions`: if the space uses versions, the current one (the most recent not yet released), unless told otherwise.
4. `set_card_members`: whoever the person names. If they say "for me", use their name or email if you already know it; otherwise, ask.
5. If the person sent screenshots or files, attach them (see the `attach-file` skill).

Finish with the new card's reference (e.g. `APP-31`), its column and its labels.
