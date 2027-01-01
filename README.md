# SuperDoc bonus examples

Small, self-contained example apps.

| Example | What it shows |
|---|---|
| [`floating-textbox-sdt-app`](floating-textbox-sdt-app/README.md) | Add a floating text box with a content control (SDT) to a DOCX, built with SuperDoc |
| [`PDF-Render`](PDF-Render/README.md) | Fill, sign and download PDF forms, built with EmbedPDF and pdf-lib |

## Run an example

Each folder is its own npm project. With Node.js 22 (22.12 or later) or 24:

```bash
cd floating-textbox-sdt-app
npm ci
npm run dev
```

Use the same commands in `PDF-Render`. It creates its sample form the first time it starts.

Dependencies come from npm under their own licenses. SuperDoc's DOCX engine is
[proprietary](https://docs.superdoc.dev/resources/docx-engine-license) and may not be redistributed,
so do not commit `node_modules` or build output.
