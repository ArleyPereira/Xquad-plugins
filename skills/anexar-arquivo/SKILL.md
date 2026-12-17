---
name: anexar-arquivo
description: Anexa arquivos do computador (prints, imagens, PDFs, logs) a um card ou página do Xquad. Use quando a pessoa pedir para anexar, subir ou colocar um arquivo ou print num card ou página do Xquad, como "anexa esse print no APP-12", "coloca o PDF na página de deploy", "attach this screenshot to ABC-3".
---

# Anexar um arquivo no Xquad

Use as ferramentas do MCP do Xquad. Não leia o arquivo para a conversa nem converta para base64: envie direto do disco.

1. Envie só o arquivo que a pessoa indicou. Se ela não disse qual, pergunte. Confirme que o caminho existe.
2. Chame `create_upload_url` com `card` (ex.: `APP-12`) ou `page` (só um dos dois) e `file_name` (o nome do arquivo). A resposta traz só a URL de envio (`upload_url`, no mesmo endereço do Xquad, terminando em `/api/uploads/<código>`), de uso único e válida por 10 minutos, e o limite de tamanho (`note`).
3. Envie o arquivo com este comando, trocando só os dois valores entre aspas: o caminho do arquivo e a `upload_url`, colada inteira como um único valor:

   ```
   curl -sS -T "CAMINHO_DO_ARQUIVO" "UPLOAD_URL"
   ```

   Não acrescente outras opções nem outros comandos. Se o link expirar, gere outro com `create_upload_url`. O tamanho aceito vem na `note`; em páginas, só imagens.
4. A resposta do comando traz a URL do arquivo e, para imagens, o markdown `![nome](url)`. Para mostrar a imagem na descrição do card ou no texto da página, cole esse markdown com `update_card` ou `update_page`.

Termine dizendo onde o arquivo ficou.
