# IPBeja academic report template

A small, standalone XeLaTeX project aligned to the IPBeja academic-document rules (September 2024). It follows the structure and useful capabilities of JPB's official `Formato IPBeja` template without requiring its custom class, extensive macros, bundled sample prose, or nested build tooling.

## Build

Requirements: XeLaTeX, Biber, and TeX Live packages for `fontspec`, `babel`, `biblatex-apa`, `geometry`, `setspace`, `titlesec`, `fancyhdr`, `caption`, `listings` and `hyperref`.

```sh
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

Run all commands from this directory. The EB Garamond font files (OFL-licensed; see `fonts/eb-garamond/OFL.txt`) and institutional logo are included, so the template does not depend on host font installation. Do not edit the generated PDF; edit `.tex` files and rebuild.

## Start a document

1. Replace the bracketed fields in `main.tex` (institution/school/programme, course, title, optional subtitle, full author name, supervisor/declaration and year).
2. Write the Portuguese summary and English abstract in `frontmatter/abstracts.tex`; each must be 100–250 words, followed by 3–6 semicolon-separated keywords on the same page.
3. Replace the example text in `chapters/01-introducao.tex`, `02-desenvolvimento.tex`, and `03-conclusao.tex`; add or rename chapter files and corresponding `\input` lines as needed.
4. Add cited sources to `main.bib`; cite them in the text with `\textcite{key}` (narrative) or `\parencite{key}` (parenthetical). The APA author-date bibliography includes only cited sources.
5. Uncomment optional front/back-matter inputs only when they apply. Indices for figures/tables/listings are required only when that category has **more than five** items; an abbreviation list is justified at **five or more** entries. Cite each appendix/annex in the text.
6. Review the generated PDF against [`NORMAS.md`](NORMAS.md); LaTeX cannot verify word counts, source permissions, factual accuracy or every exceptional APA case.

## Included capabilities

- Norm-compliant A4, 12 pt EB Garamond, 1.5 spacing, paragraph indent, margins and hierarchy/page numbering.
- Institutional cover and title page, with optional jury, dedication, acknowledgements, acronym/symbol lists, contents, figure/table/code lists, glossary, bibliography, appendices and annexes.
- Figures, tables, code listings, footnotes, clickable citations/references and Portuguese/English front matter.
- APA 7 author-date citations through BibLaTeX/Biber, with full institutional author names in references.

## Project layout

- `main.tex`: the complete, editable document setup and order of sections.
- `frontmatter/`: abstracts and optional preliminary pages.
- `chapters/`: sample body chapters.
- `appendices/`, `annexes/`, `glossary/`: optional back matter examples.
- `main.bib`: bibliography database.
- `fonts/eb-garamond/`, `resources/`: bundled font and official IPBeja logo.
- `NORMAS.md`: consolidated checklist and resolved differences between the three supplied PDFs and JPB template.

The template deliberately avoids a custom document class, bespoke cover macros, build scripts, Python and a Pandoc template. Use standard LaTeX commands and packages; preserve the cited institutional requirements while changing content.
