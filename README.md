# Honours Report

Edit the title and author in `main.tex`. Write chapters in `chapters/` and include each one with `\input` in `main.tex`.

With latexmk and pdfLaTeX installed, run this from the repository root to build the PDF and rebuild when you save changes.

```sh
latexmk -pdf -pvc -outdir=build main.tex
```

Open `build/main.pdf` to read the report.

## Pull request contributions

Use one Markdown page per PR at `<contributor>/<PR number>/README.md`. Link the original PR, then include **What was done**, **What improved**, **Impact**, and **Screenshots**, in that order. Describe the observed outcome in Impact. Store images beside the page and identify what each shows.

### Raman Gupta

- [#2581 — Showing association classes in diagrams](raman/2581/README.md)
- [#2596 — Editing and filtering association classes](raman/2596/README.md)
- [#2601 — Generating Java for specialized association roles](raman/2601/README.md)
- [UmpleOnline #144 — Opening legacy models and shared source links](raman/144/README.md)
- [UmpleOnline #155 — Selecting association source from a class diagram](raman/155/README.md)
