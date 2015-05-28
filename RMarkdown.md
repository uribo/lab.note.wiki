# YAML HEADER

## Output: PDF

```yaml
output:
  pdf_document:
    toc: true
    toc_depth: 3
    highlight: tango
    fig_caption: true
    latex_engine: lualatex
  fontsize: 12pt 
  geometry: top=20truemm, bottom=20truemm, left=20truemm, right=20truemm
```

# Tips

## Multiple authors

in YAML header

```yaml
author:
  - Adam
  - Eve
```

ref) https://github.com/rstudio/rmarkdown/issues/353

## Link in document

```md
# header

[link](#header)

## 2nd header

[link](#2nd-header)
```

# Template

ex) `/Library/Frameworks/R.framework/Versions/3.1/Resources/library/rmarkdown/rmarkdown/templates`

templateパッケージの`inst/rmarkdown/templates`内、`my.template`フォルダにつぎの２つのファイルを設置

ref) https://github.com/uribo/lab.note/tree/master/inst/rmarkdown/templates

* template.yaml
* skeleton/skeleton.Rmd