---
name: attach-file
description: Attaches files from the computer (screenshots, images, PDFs, logs) to an Xquad card or page, sent straight from disk. Use when the person asks to attach, upload or add a file or screenshot to an Xquad card or page, such as "attach this screenshot to ABC-3", "add the PDF to the deploy page", "anexa esse print no APP-12", "coloca o PDF na página de deploy".
---

# Attach a file in Xquad

## Language

- **Chat:** always reply in the language the person wrote in.
- **Board:** card titles, descriptions and comments, checklists and pages are written in the space's language (the one its existing cards and pages use); if unsure, in the person's language. Never write in English just because this guide is in English.
- **Interface terms** you quote (column names, labels, versions) stay exactly as they appear on the board, untranslated.

Use the Xquad MCP tools. Do not read the file into the conversation or convert it to base64: send it straight from disk.

1. Send only the file the person pointed to. If they did not say which, ask. Check that the path exists.
2. Call `create_upload_url` with `card` (e.g. `APP-12`) or `page` (only one of them) and `file_name` (the file's name). The response has only the upload URL (`upload_url`, on the same Xquad address, ending in `/api/uploads/<code>`), single-use and valid for 10 minutes, and the size limit (`note`).
3. Send the file with this command, replacing only the two quoted values: the file path and the `upload_url`, pasted whole as a single value:

   ```
   curl -sS -T "FILE_PATH" "UPLOAD_URL"
   ```

   Do not add other options or other commands. If the link expires, create another with `create_upload_url`. The accepted size comes in the `note`; on pages, images only.
4. The command's response has the file's URL and, for images, the markdown `![name](url)`. To show the image in the card's description or in the page text, paste that markdown with `update_card` or `update_page`.

Finish by saying where the file ended up.
