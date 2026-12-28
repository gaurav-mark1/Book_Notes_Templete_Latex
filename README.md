# Book Notes LaTeX Template

1. Edit `metadata.tex` (title, author, publisher, ISBN ...).
2. Put figures of chapter N in `images/ch_NN-images/` and use `\includegraphics{file.png}`.
3. Write notes in `chapters/ch_NN.tex`. To add a chapter, copy a file and add an `\include` line in `main.tex`.
4. Add references to `backmatter/references.bib`.

Build:  `latexmk -pdf main.tex`
Manual: pdflatex main && biber main && makeindex main && pdflatex main && pdflatex main
