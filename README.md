# Honours Report

Edit the title and author in `main.tex`. Write chapters in `chapters/` and include each one with `\input` in `main.tex`.

With latexmk and pdfLaTeX installed, run this from the repository root to build the PDF and rebuild when you save changes.

```sh
latexmk -pdf -pvc -jobname=58_FinalReport_UmpleAndUmpleOnline -outdir=build main.tex
```

Open `build/58_FinalReport_UmpleAndUmpleOnline.pdf` to read the report.

## Pull request contributions

Use one Markdown page per PR at `<contributor>/<PR number>/README.md`. Link the original PR, then include **What was done**, **What improved**, **Impact**, and **Screenshots**, in that order. Describe the observed outcome in Impact. Store images beside the page and identify what each shows.

### Raman Gupta

- [#2581 — Showing association classes in diagrams](raman/2581/README.md)
- [#2596 — Editing and filtering association classes](raman/2596/README.md)
- [#2601 — Generating Java for specialized association roles](raman/2601/README.md)
- [UmpleOnline #144 — Opening legacy models and shared source links](raman/144/README.md)
- [UmpleOnline #155 — Selecting association source from a class diagram](raman/155/README.md)

### Aryan Gupta

- [#2550 — Documenting library and URL use statements](aryan/2550/README.md)
- [#2559 — Removing dead example menus that logged PHP warnings](aryan/2559/README.md)
- [#2560 — Drawing enumeration boxes on class diagrams](aryan/2560/README.md)
- [#2562 — Documenting warning W7002 in the user manual](aryan/2562/README.md)
- [#2582 — Keeping temporary UmpleOnline models out of search engines](aryan/2582/README.md)
- [#2583 — Hiding editing menus in read-only Graphviz diagrams](aryan/2583/README.md)

### Simon Tougas-Fryzuk

- [#2530 — Replacing broken manual links in compiler messages](simon/2530/README.md)
- [#2547 — Restoring earlier versions of a model in UmpleOnline](simon/2547/README.md)
- [#2551 — Keeping compiler requests out of the shared model folder](simon/2551/README.md)
- [#2608 — Deleting a class without damaging similarly named classes](simon/2608/README.md)
- [#2610 — Splitting umple_action.js by feature](simon/2610/README.md)
