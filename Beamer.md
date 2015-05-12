
## beamer template

* title (color, font, size)
* subtitle (color, font, size)
* author (color, font, size)
* normal text (color, font, size)
* date (color, font, size)
* frametitle (color, font, size)

```tex
\setbeamertemplate{itemize items}{\textcolor{Orange1}{\faCaretRight}}
\setbeamertemplate{itemize/enumerate subbody begin}{\footnotesize}
\setbeamerfont{title}{size = \fontsize{36}{16}} \setbeamercolor{title}{fg = Blue1}
\setbeamerfont{subtitle}{size = \Large} \setbeamercolor{subtitle}{fg = Blue2}
\setbeamerfont{author}{size = \large} \setbeamercolor{author}{fg = Blue1}
\setbeamercolor{normal text}{fg = Black1}
\setbeamerfont{date}{size = \normalsize, series = \itshape} \setbeamercolor{date}{fg = Grey1}
\setbeamercolor{background canvas}{bg = White1}
\setbeamerfont{frametitle}{size = \huge, series = \bfseries} \setbeamercolor{frametitle}{fg = Blue1}
\setbeamertemplate{frametitle}{\color{Blue1} \bfseries\insertframetitle\par\vskip-12pt {\Large \hrulefill \hspace{0.1cm} \textcolor{Green2}{\faTree}}}
\setbeamercolor{block title}{bg = Grey1!40, fg = Black1}
\setbeamercolor{block body}{bg = Blue2!10, fg = Black1}
\setbeamerfont{footnote}{size = \tiny}
```

## multi column

use `columns`

```tex
\begin{columns}[T]
  \begin{column}[T]{5cm}

    side A

  \end{column}
  \begin{column}[T]{5cm}

    side B

  \end{column}
\end{columns}
```

