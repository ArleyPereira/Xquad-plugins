---
name: board-status
description: Shows how an Xquad board is doing. Summarizes what is in development, in testing and done, without listing everything. Use when the person asks about the progress of a board, project or sprint in Xquad, such as "board status", "what's in progress in APP?", "what's left to test?", "what can we ship?", "como está o quadro?", "o que está em andamento no APP?", "o que falta testar?", "o que dá para subir?".
---

# Xquad board status

## Language

- **Chat:** always reply in the language the person wrote in.
- **Board:** card titles, descriptions and comments, checklists and pages are written in the space's language (the one its existing cards and pages use); if unsure, in the person's language. Never write in English just because this guide is in English.
- **Interface terms** you quote (column names, labels, versions) stay exactly as they appear on the board, untranslated.

Use the Xquad MCP tools.

1. Find the space from the conversation or the project. If unsure, `list_spaces` and ask.
2. `get_board` for the space. If there is an active sprint (`activeSprint`), give its name and how long until it ends.
3. Group by what matters, in the board's column order:
   - **In development**: the cards in the `devColumn`, with who is on each one;
   - **Waiting for testing or review**: the columns between development and the final one;
   - **Done**: what recently reached the final column, if useful;
   - **Overdue**: cards past their due date, if any.
4. Show each card's reference and title on one line. Do not list intake columns (e.g. Backlog, To do) in full: just say how many cards they have, unless the person asks.
5. If the question is specific ("what's left to test?"), answer only that.

Be brief: the goal is for the person to understand the board in a few seconds.
