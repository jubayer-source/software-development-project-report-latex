# Software Development Project Report - LaTeX

This repository contains the LaTeX source code for a software development project report on an E-Shop application.

## Project Structure

- `report/` - Main LaTeX files
  - `report.tex` - Main document file
  - `bibliography.bib` - Bibliography references
  - `chapters/` - Individual chapter files
  - `preliminary/` - Front matter (title page, abstract, etc.)
  - `images/` - Project screenshots and figures
  - `appendix/` - Source code appendix

## Compilation

To compile the LaTeX document:

```bash
cd report
pdflatex report.tex
bibtex report
pdflatex report.tex
pdflatex report.tex
```

Or use your preferred LaTeX editor (Overleaf, TeXstudio, etc.)

## Requirements

- LaTeX distribution (TeX Live, MiKTeX, etc.)
- Required packages (see report.tex for package imports)

## Project Description

This report documents the development of an E-Shop web application, including:
- System analysis and design
- Implementation details
- Testing and evaluation
- Source code documentation

## Author

Jubayer

## License

This project is for academic purposes.
