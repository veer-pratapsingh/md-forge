# md forge

Convert files to markdown, right in your browser — and see exactly how many tokens (and dollars) you'd save vs feeding the raw file to an LLM.

Nothing gets uploaded. All conversion happens client-side using [mammoth](https://github.com/mwilliamson/mammoth.js), [pdf.js](https://mozilla.github.io/pdf.js/), [SheetJS](https://sheetjs.com/), and [Turndown](https://github.com/mixmark-io/turndown). Token counts use [gpt-tokenizer](https://github.com/niieani/gpt-tokenizer) with the `cl100k_base` encoding (GPT-4 / GPT-3.5-turbo), a solid proxy for most modern models.

## What it shows

For every file you drop in:

- **Raw tokens** — what you'd spend if you sent the file's underlying content as text (raw XML for `.docx`/`.xlsx`/`.pptx`, base64 for PDFs, the file itself for text-based formats)
- **Markdown tokens** — the clean output this tool produces
- **Savings** — the difference, plus a % reduction and an estimated $ cost saved at your chosen rate (presets for GPT-4o, GPT-4o mini, Claude Sonnet, Claude Opus)

## Supported formats

- **Documents** — `.pdf`, `.docx`, `.rtf`, `.pptx` (text)
- **Spreadsheets** — `.xlsx`, `.xls`, `.csv`, `.tsv` → markdown tables
- **Structured** — `.json`, `.xml`, `.yaml`, `.toml`, `.ini` → fenced code blocks
- **Web** — `.html`, `.htm` → clean markdown
- **Code & text** — `.md`, `.txt`, `.js`, `.py`, `.ts`, `.rs`, `.go`, and more

## Run locally

Any static file server works. The easiest:

```bash
npx serve .
```

Then open http://localhost:3000.

## Deploy to Vercel

### Option A — one-click via GitHub

1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the repo
4. Leave all settings as defaults (Framework Preset: **Other**)
5. Click **Deploy**

Done. Vercel serves `index.html` at the root automatically.

### Option B — Vercel CLI

```bash
npm i -g vercel
vercel
```

Follow the prompts. First run creates the project; subsequent runs redeploy.

For a production alias:

```bash
vercel --prod
```

### Option C — drag and drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire folder onto the page
3. Deploy

## File structure

```
md-forge/
├── index.html      # the entire app
├── vercel.json     # security headers + clean URLs
├── package.json    # metadata + local dev script
└── README.md
```

## License

MIT
