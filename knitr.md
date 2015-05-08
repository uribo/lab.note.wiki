## 画像ファイルの保存先

`images/` フォルダに保存する場合。

### chunk内で指定

```
```{r, fig.path = "dir/"}
...
```

### knitr::opts_chunkで指定

```{r}
opts_chunk$set(fig.path = "images/")
```

> lab.noteでは`Figure/`以下に保存することを初期設定としている。knitr自体の初期設定では`figure/`