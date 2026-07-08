# Design Notes — Document Translation Pipeline

Companion to `Document_Translation.json`. Covers the design decisions behind the workflow, how failures behave today, and the hardening roadmap.

## Design decisions

**A single Config node as the control plane.** Every behavioral knob — target languages, folder IDs, notification recipient, Notion toggle — lives in one Set node at the top of the flow, merged into the trigger payload via `Merge Configuration`. Downstream nodes read from `$('Config')` rather than hardcoding values. The effect: a non-developer can retarget the entire pipeline (new client, new language set, new folders) by editing one node, and the diff is reviewable at a glance.

**Format-specific extraction, format-agnostic everything else.** A Switch node routes by MIME type (with a filename-extension fallback for Markdown, which Drive often serves as `text/plain`) into four dedicated download+extract paths. All four converge on `Format Text Data`, which normalizes to one contract: `extractedText`, `originalFilename`, `fileExtension`, plus the config fields. Everything after that point neither knows nor cares what format arrived — adding a new input format means adding one branch, not touching the pipeline.

**Fan-out over loops.** `Split by Language` turns one document into N items (one per target language) using n8n's Split Out node rather than an explicit loop. Each item flows through the identical translate → name → convert → save path, and n8n's item model handles the parallelism. Adding Korean support is adding `"KO"` to an array.

**Provenance in the filename.** Output naming is `originalname_SRC-TGT.txt`, where SRC is DeepL's *detected* source language — not an assumed one. A file called `M20_Manual_ZH-DE.txt` tells you the source was detected as Chinese and the target was German without opening anything. This matters when a "Chinese" vendor manual turns out to have English sections: the detection is recorded, not assumed away.

**Aggregate before notifying.** The naive design sends one email per translation — a 6-language batch means 6 pings and a trained-to-ignore-it inbox. Instead, `Aggregate Translations` collapses the batch and `Prepare Notification` builds a single summary (file, languages, count, timestamp). One document in, one email out.

**Notion logging behind a toggle, off the critical path.** The audit trail (file, language pair, timestamp, Drive link per translation) is genuinely optional: an IF node checks `enableNotion`, and the false branch merges straight through. Teams that want a localisation log flip one boolean; teams that don't never pay the API calls.

**DeepL, not an LLM, for the translation itself.** Straight technical translation is a task where DeepL is deterministic, cheap, and strong on EN↔DE. An LLM belongs in *post-editing* — enforcing a robotics terminology glossary ("AMR" stays "AMR", "Not-Aus" not "Notfall-Stopp"), tone adaptation — as a second pass, where its judgement adds value instead of variance. That pass is roadmap, deliberately not bolted into v1.

## Failure behavior today

- **Trigger cadence:** the Drive trigger polls every minute; a missed poll self-heals on the next cycle (Drive trigger state is persisted by n8n).
- **Per-language isolation:** because languages are independent items after the split, a DeepL failure on one language fails that item's path without corrupting sibling translations in the same run.
- **Failure visibility:** a failed execution is visible in n8n's execution log; since the summary email only fires after aggregation, a partial failure = no "complete" email, which is itself the signal that something needs a look. Fail loud beats fail silent.

## Hardening roadmap

In priority order — each is a deliberate v1 omission, not an oversight:

1. **Retry on the network nodes.** `retryOnFail` (3×, 5s) on the DeepL, Drive download/upload, and Gmail nodes — transient 429s/timeouts should recover without a human.
2. **Error branch + degraded notification.** `onError: continueErrorOutput` on the DeepL node routing to a "translation failed for language X" email, so a partial batch reports itself instead of silently producing 5 of 6 files.
3. **Large-document chunking.** DeepL's per-request size limit means very large manuals need paragraph-boundary chunking and reassembly before/after the translate node.
4. **Duplicate-file guard.** A seen-files check (Drive file ID against a small store) so re-uploads and Drive sync quirks don't re-translate a 100-page manual.
5. **Format-preserving output.** Swap text extraction + `.txt` output for DeepL's Document API on the PDF/DOCX paths, preserving layout, images, and tables.
6. **Glossary post-edit pass.** An LLM node after DeepL enforcing the robotics terminology glossary, with the same validate-then-deliver pattern.
7. **Global error workflow.** n8n Error Workflow as the last-resort net for anything unhandled.
