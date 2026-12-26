# Book Translator

A clean-room, Markdown-only agent skill for translating a book/PDF chapter by chapter with consistent names and terms.

## What it does

1. Extracts text from a PDF and checks extraction quality.
2. Splits the book into chapters.
3. Builds a **glossary first** — one source term = one translation, everywhere.
4. Translates in chunks of ~1,500–2,500 words, carrying the glossary, a style sheet, and a short summary of the previous chunk for context.
5. Runs QA per chapter: paragraph count, headings, glossary consistency, no missing/repeated chunks.
6. Delivers one file per chapter plus a `progress.md` log so work resumes where it stopped.

## Use

Give [`SKILL.md`](SKILL.md) to your AI agent (Muse, Claude, or similar skills-compatible agent), then send it a PDF/book you own, wrote, have permission for, or that is public domain, and ask for a translation.

Example output layout:

```text
book-translations/<book-slug>/
  glossary.md
  progress.md
  ch01-source.md  ch01-ar.md
  ch02-source.md  ch02-ar.md
```

## Principles

- **Local & private:** book text is never uploaded to an external translation site/API without explicit approval.
- **Rights first:** translate only books you own / have permission for / public domain, for personal use. Never publish or sell a translation of a copyrighted book.
- **No invented passages:** unreadable pages are marked and reported.
- **Consistency beats elegance:** the same term is never translated two ways.

## License

MIT — see [LICENSE](LICENSE).
