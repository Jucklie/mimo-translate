# MiMo Translate 🌐

Context-aware AI translation powered by MiMo-Reasoning-V2.5. Not word-by-word — meaning-by-meaning.

## Features

- **Context-Aware** — Understands full paragraph context before translating
- **Tone Preservation** — Maintains formal, casual, technical, or humorous tone
- **Multiple Styles** — Get formal, casual, and literal variants
- **Code-Aware** — Preserves code blocks while translating comments/docs
- **Document Mode** — Upload PDFs, DOCX, markdown with formatting preserved
- **API Access** — REST API with batch translation and streaming

## Supported Languages

English, 中文, 日本語, 한국어, Bahasa Indonesia, Español, Français, Deutsch, and 20+ more.

## Quick Start

```bash
pip install mimo-translate

# CLI usage
mimo-translate "Hello world" --to zh
mimo-translate file.md --to ja --style formal

# Python SDK
from mimo_translate import translate
result = translate("The early bird catches the worm", target="zh")
```

## Tech Stack

- Python 3.11
- FastAPI (REST API)
- MiMo-Reasoning-V2.5 (Translation engine)
- React (Web UI)
- Redis (Caching layer)

## License

MIT

## Author

[Jucklie](https://github.com/Jucklie)
