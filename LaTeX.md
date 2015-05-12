## 改行する \newline

```tex
line1 \newline line2
```

## 文字の色 text color

ref) [report/skeleton/skeleton.Rmd ](https://github.com/uribo/lab.note/blob/master/inst/rmarkdown/templates/report/skeleton/skeleton.Rmd)

```tex
\definecolor{Black1}{RGB}{43,40,40}
\definecolor{Green1}{HTML}{17CCB7}
```

```tex
\textcolor{Green1}{text}
```

### `color`パッケージ 

## 文章を字下げ（インデント）しない \noindent

```tex
\noindent
```

## 特殊フォントを表示させる

### [pifont](https://www.ctan.org/pkg/pifont)パッケージ

```tex
usepackage{pifont}
\ding{192} % ➀
```

## 日本語フォントを使う

Hiragino Kaku Gothic Pro, YuGo-Medium...

## 表を縦向きにする

### `landscape`を使う。

```tex
\begin{landscape}
\begin{table}[ht]
...
\end{table}
\end{landscape}
```

### `rotating`を使う

`xtable`パッケージでは、プリアンブルに`roatating`パッケージの指定がしてあれば`r print(floating.environment = "sidewaystable")`で横向きの表が出力される