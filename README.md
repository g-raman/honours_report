# Honours Report

Edit the title and author in `main.tex`. Write chapters in `chapters/` and include each one with `\input` in `main.tex`.

With latexmk and pdfLaTeX installed, run this from the repository root to build the PDF and rebuild when you save changes.

```sh
latexmk -pdf -pvc -outdir=build main.tex
```

Open `build/main.pdf` to read the report.
