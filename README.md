# TRACES Beamer Template

**Author:** Omar Kahol  
**Email:** omar.kahol@inria.fr

Beamer presentation theme for TRACES (TRAining the next generation iCE researcherS).

Follows the design guidelines of the consortium.

Requires the package [PGF/TikZ](https://www.ctan.org/pkg/pgf) to be installed in your LaTeX distribution.

## Demo

![Title Page Demo](demo-titlepage.png)

The template includes a comprehensive demonstration file (`main.tex`) illustrating the:
- Title page
- Text formatting and lists
- Mathematical equations and matrices
- Tables with professional styling
- Block environments (standard, alert, example)
- Multi-column layouts
- Table of contents with section navigation

## Installation

### Manual Installation

1. Download or clone this repository
2. Copy the following files into the same folder as your LaTeX source file:
   - `beamerthemetraces.sty`
   - `beamercolorthemetraces.sty`
   - `beamerinnerthemetraces.sty`
   - `beamerouterthemetraces.sty`
   - The folder `beamerthemetraces_img/` (contains logos and decorations)

### Quick Start

Create a new `.tex` file and use the following minimal example:

```latex
\documentclass{beamer}

\usetheme{traces}

\usepackage[utf8]{inputenc}

% Customize your information
\name{Your Name}
\institution{Your Institution}
\email{your.email@example.com}

\title{Your Presentation Title}
\subtitle{Optional Subtitle}

\begin{document}

\begin{frame}
    \maketitle
\end{frame}

\begin{frame}{First Slide}
    Your content here
\end{frame}

\end{document}
```

## Customization

### Personal Information

The theme provides three commands to customize the information displayed on the title page:

```latex
\name{Your Name}
\institution{Your Institution}
\email{your.email@example.com}
```

These commands should be placed in the preamble, before `\begin{document}`.

### Table of Contents

To add an automatic table of contents that appears before each section:

```latex
\AtBeginSection[]
{
  \begin{frame}
    \frametitle{Table of Contents}
    \tableofcontents[currentsection]
  \end{frame}
}
```

### Block Styles

The default block style uses rounded corners with shadows. You can modify this by adding one of the following to your preamble after loading the theme:

```latex
\setbeamertemplate{blocks}[rounded][shadow=false]
```

or

```latex
\setbeamertemplate{blocks}[default][shadow=false]
```

### Itemize Symbols

The theme uses square bullets for first-level items and triangles for second-level items. To customize:

```latex
\setbeamertemplate{itemize items}[circle]
\setbeamertemplate{itemize subitem}[square]
```

Available options include: `circle`, `square`, `triangle`, `ball`, etc.



## Building Your Presentation

### Using make

If you have `make` installed, simply run:

```bash
make
```

This will compile the presentation using the included `makefile`.

### Manual Compilation

Using pdfLaTeX:

```bash
pdflatex main.tex
pdflatex main.tex  # Run twice for proper references
```

Using latexmk (recommended):

```bash
latexmk -pdf main.tex
```

### Custom Font (XeLaTeX)

To use a custom system font with XeLaTeX:

```latex
\usepackage{ifxetex}
\ifxetex
    \usepackage{fontspec}
    \setsansfont[Scale=0.95]{Arial}  % or any other font
\fi
```

Then compile with:

```bash
xelatex main.tex
```



## Requirements

- LaTeX distribution (TeX Live, MiKTeX, etc.)
- PGF/TikZ package
- Standard packages: `inputenc`, `amsmath` (for mathematical content)
- Optional: `booktabs` (for professional tables)

## License

This theme is designed for the TRACES consortium and follows their visual identity guidelines.

## Acknowledgments

This project has received funding from the European Union's Horizon Europe research and innovation programme under the Marie Skłodowska-Curie grant agreement No 101072551 (TRACES).
