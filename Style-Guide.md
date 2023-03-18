## LaTeX

### Tex files
Tex files use kebab-case (hyphen-case)

#### Labels
Labels must be prepended with a three-letter abbreviation of the type the label refers to and a colon. Like files, they use kebab-casing.

For example, a section label would be sec:this-is-a-section-label, and a table would tab:this-is-a-table-label.

###### Example
```tex
\section{Introduction}\label{sec:introduction}
```

### Bibliography
The bibliography follows the IEEE citation style. The bib file should contain misc, article, book, and inproceedings. All variants should at least follow the format in the example.

###### Example
```bib
@misc{d-runge,
  author  = {{Daniel Runge Petersen}},
  url     = {https://github.com/AAU-Dat/templates},
  title   = {AAU-Dat templates},
  urldate = {2022-08-17}
}
```