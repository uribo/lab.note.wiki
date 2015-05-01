## 文章を字下げ（インデント）しない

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

`landscape`を使う。

```tex
\begin{landscape}
\begin{table}[ht]
...
\end{table}
\end{landscape}
```