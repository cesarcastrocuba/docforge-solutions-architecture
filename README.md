# DocForge solutions architecture examples

Worked architecture cases from the Solutions Architecture Handbook, each with the documents an architect writes for it, built with DocForge.

Each folder under `cases/` is one scenario with the documents an architect writes for it.
Every document is a DocForge draft; its outputs (DOCX, PDF, Markdown, Quarto, HTML and, for
decks, PPTX) and every diagram (SVG, PNG, PDF, Mermaid and the DocForge YAML) can be
downloaded from the site and from each release.

## Build

```sh
uv tool install "docforge @ $(sed -n 's/^source = //p' docforge.lock)@$(sed -n 's/^ref = //p' docforge.lock)"
make build    # every document in every format
make check    # validate every document
make site     # the site pages and downloads under site/ (Quarto renders them)
```

## Licence

The documents and diagrams are under CC BY-SA 4.0 (`LICENSE`); the build files are under MIT
(`LICENSE-CODE`). See `NOTICE.md` for attribution and provenance.
