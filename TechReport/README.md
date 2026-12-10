# Technical Report Template

A reusable, brand-neutral LaTeX template for research and engineering reports.
It combines a prominent title/abstract front page and early overview figure
with a familiar single-column paper body, serif reading text, sans-serif
headings, blue cross-references, and restrained running metadata.

See `preview.pdf` for a compiled two-page sample.

## Build

Compile with pdfLaTeX and BibTeX:

```text
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The template uses `newtx`, `tcolorbox`, `tikz`, `titlesec`, `natbib`, and
`fancyhdr`, all available in a standard TeX Live installation. Edit `main.tex`
for the title, author block, abstract, keywords, report number, and content.
Replace the overview diagram with a figure that summarizes your own work.

## Design references

The layout was independently assembled after studying the user-provided
*Universal Brain Model* report and arXiv:2611.36444. It takes broad cues from
the prominent abstract panel and first-page overview figure, plus restrained
report metadata and blue links. No logos, figures, text, or source code from
those documents are included. This project is not affiliated with Meta or the
authors of either paper.
