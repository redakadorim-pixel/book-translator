---
name: book-translator
description: Use when the user sends a PDF/book to translate — split into chapters, build a glossary first, translate chunk by chunk with consistent names/terms, and deliver chapter files with a progress log.
---

# Book Translator (clean-room, local)

Trigger: user sends a PDF/book (or a chapter) and asks for translation, e.g. English/French → Arabic/Darija, or Arabic → English.

## Rights check first
1. Translate only books the user owns, wrote, has permission for, or that are public domain — for personal use.
2. Never publish, sell or redistribute a translation of a copyrighted book. If he wants to share/publish, stop and say why; offer a summary/review in his own words instead.
3. Keep the file local; never upload it to an external translation site/API without explicit approval.

## Workflow
1. **Intake**: record file name, pages, source language, target language (default: Arabic, Moroccan Darija explanations only if asked), and whether the user wants full text or chapter by chapter.
2. **Extract text**: `pdftotext -layout` if available, else Python `pypdf`. Check extraction quality on 3 sample pages (start/middle/end). Scanned/image PDF with no text layer: say so plainly, OCR only the pages needed first — do not promise the whole book fast.
3. **Split into chapters**: use the PDF table of contents/bookmarks first; else detect headings (`Chapter`, `Chapitre`, `الفصل`, numbered headings) and page breaks. Save one source file per chapter: `ch01-source.md`, `ch02-source.md`, … in `book-translations/<book-slug>/`. Report chapter count + page ranges before translating.
4. **Build the glossary before translating**: scan the whole extracted text for recurring proper names, places, invented terms and repeated key concepts. Write `glossary.md` as a table: source term | chosen translation | note. One term = one translation, everywhere. Show the glossary to the user only if a name choice is genuinely theirs; otherwise decide and keep it consistent.
5. **Style sheet** (top of `glossary.md`): target register (e.g. فصحى مبسطة), how dialogue is marked, numbers/dates format, units kept or converted, footnotes kept at chapter end.
6. **Translate chunk by chunk**: chunks of ~1,500–2,500 words, never cutting mid-paragraph. Carry into each chunk: the glossary, the style sheet, and a 3-line summary of the previous chunk (who/where/what changed) so pronouns and context stay right. Preserve headings, paragraph order, lists, dialogue line breaks and footnote markers. Translate meaning, not word-for-word; keep the author's tone; do not add explanations inside the text — translator notes go in [brackets] and are listed at chapter end.
7. **Names/numbers lock**: names, numbers, dates and quoted terms must match the glossary/source exactly. After each chapter, grep the translation for glossary terms and for any source-language name left untranslated by accident.
8. **QA per chapter**: paragraph count source vs translation (must match, or explain merges), no missing chunk, no repeated chunk, headings present, glossary terms consistent. Fix before delivering.
9. **Deliver + progress**: one file per chapter `ch01-<target>.md` (convert to PDF/DOCX only if asked), plus `progress.md`: chapters done/total, words, date, next chapter. Resume from `progress.md` — never restart a finished chapter.
10. **Report honestly**: pages/chapters done, any pages that failed extraction, and the next chapter. A whole book is many sessions; say the real pace, never promise a full book in one sitting.

## Output layout
```
book-translations/<book-slug>/
  glossary.md        (glossary + style sheet)
  progress.md
  ch01-source.md  ch01-ar.md
  ch02-source.md  ch02-ar.md
```

## Red lines
- No external upload/API for the book text without explicit approval (privacy + copyright).
- No invented passages: if a page is unreadable, mark `[صفحة غير مقروءة: p.N]` and report it.
- Glossary consistency beats elegance: never translate the same term two ways.

<!-- Clean-room skill: original Markdown workflow, no external code or text copied. No scripts/hooks. -->
