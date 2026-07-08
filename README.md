# Document Translation Pipeline

An n8n workflow that turns a Google Drive folder into a **translation dropbox**: drop a document in, and translated copies in every configured language appear in an output folder minutes later — followed by a single summary email. Zero touches between drop and delivery.

Built at inMotion Robotic GmbH to localise Chinese vendor robotics documentation (user manuals, software development handbooks) into English and German for the DACH market, replacing a multi-day, multi-person translation loop.

![Workflow on the n8n canvas](inMotion_Translation_n8n.png)

## How it works

```
Google Drive Trigger (inbox folder, polls every minute)
        │
        ├──→ Config (single control panel: languages, folders, email, Notion toggle)
        │
        ▼
Detect File Format ──→ PDF ──────→ Extract Text from PDF ─┐
                  ├──→ DOCX/GDoc → Extract Text from DOCX ─┤
                  ├──→ TXT ──────→ Read TXT File ──────────┤
                  └──→ Markdown ─→ Read Markdown File ─────┤
                                                           ▼
                                              Format Text Data (one contract:
                                              text + filename + config)
                                                           │
                                              Split by Language (1 doc → N items)
                                                           │
                                              DeepL Translate (per language)
                                                           │
                                              Generate Filename (name_SRC-TGT.txt)
                                                           │
                                              Convert Text to File → Save to Drive
                                                           │
                                    Notion enabled? ──yes──→ Record in Notion ─┐
                                                    └──no──────────────────────┤
                                                                               ▼
                                              Aggregate Translations → ONE summary email
```

23 nodes. Four format-specific extraction paths converge on a single data contract, so everything downstream — language fan-out, translation, naming, delivery, logging, notification — is format-agnostic.

## Key behaviors

- **One Config node controls everything.** Target languages (default `EN, ZH, KO, ES, FR, DE`), inbox/output folder IDs, notification recipient, and the Notion toggle live in a single Set node. Retargeting the pipeline is a settings change, not a rebuild.
- **Language fan-out via Split Out.** One document becomes N pipeline items — one per target language — each flowing through the identical translate → name → save path. Adding a language is adding a string to an array.
- **Deterministic naming.** Outputs are named `originalname_SRC-TGT.txt` using DeepL's *detected* source language (e.g., `M20_Manual_ZH-DE.txt`), so provenance is readable from the filename alone.
- **One notification, not N.** Translations are aggregated before the Gmail node, so a 6-language batch produces a single "Translation complete" email listing all languages — not six pings.
- **Optional audit trail.** A toggle routes each translation through a Notion database page (file, language pair, timestamp, Drive link) for teams that want a localisation log.

## Why DeepL and not an LLM?

Translation of technical documentation is a solved, deterministic task where DeepL is fast, cheap, consistent, and strong on the EN↔DE pair that matters here. An LLM adds latency, cost, and variance without adding quality for straight translation — the right place for an LLM in this pipeline is *post-editing* (terminology/glossary enforcement, tone adaptation), which is on the roadmap, not in the core path.

## Setup

1. Import `Document_Translation.json` into n8n.
2. Attach credentials: **Google Drive** (trigger + 4 download nodes + save node), **DeepL** (translate node), **Gmail** (notification node), and optionally **Notion**.
3. In the **Config** node, set:
   - `sourceFolderId` / `destinationFolderId` — your inbox and output Drive folder IDs (also set the inbox folder on the **Google Drive Trigger** and the output folder on **Save to Google Drive**)
   - `targetLanguages` — DeepL language codes
   - `notificationEmail` — where the summary goes
   - `enableNotion` + `notionDatabaseId` — optional logging
4. Activate the workflow and drop a PDF, DOCX, Google Doc, TXT, or Markdown file into the inbox folder.

## Limitations & roadmap

Honest scope notes — this is a working internal tool, not a claim of enterprise hardening:

- **Text-only output.** Extraction produces plain text; layout, images, and tables are not preserved. Roadmap: DeepL's Document API for format-preserving PDF/DOCX translation.
- **Happy-path first.** Retry/error branches on the DeepL and Drive nodes, a duplicate-file guard, and chunking for very large documents (DeepL request size limits) are the next hardening steps — see [`NOTES.md`](NOTES.md).
- **DeepL free tier** caps at 500k characters/month; heavy manual volumes need the paid API.

## Files

| File | Purpose |
|---|---|
| `Document_Translation.json` | The exported n8n workflow — import this |
| `NOTES.md` | Design decisions, failure handling, and hardening roadmap |
| `inMotion_Translation_n8n.png` | The workflow on the n8n canvas |
