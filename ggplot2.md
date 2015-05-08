
## 複数の図を一枚にまとめる

`gridExtra`パッケージを使用する

```r
ggplot(...) + geom_point() -> p1
ggplot(...) + geom_point() -> p2

grid.arrange(p1, p2, ncol = 1) # １列で表示（２行になる）
```

## 凡例の表示行数を変更する

初期設定では凡例は１行で表示される。たくさん凡例がある場合は複数行にわけた方が見やすい

```r
guides(colour = guide_legend(ncol = 3)
```

## 複数行からなる軸ラベル

改行位置に`\n`を使用する

ex) X軸に適用する

```r
ggplot(...) + 
  geom_() + ...
  scale_x_continuous(name = "line1\nline2")
```