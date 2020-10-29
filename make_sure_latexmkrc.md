# latexmの設定

## latexmkとは

`latexmk`とは，TeX文書のタイプセットを自動で実行してくれるツールのことです．
図表番号の参照など，タイプセットを数回行わなければならない文書であっても，必要回数分繰り返しコンパイルしてくれます．

TeX Liveをカスタムスキームでインストールした場合，`latexmk`が含まれていないときがあります．
コマンドプロンプト上で以下のコマンドを実行してエラーが生じた場合は，システムに`latexmk`が存在していません．

```console
> latexmk --version
# latexmkが入っている場合はバージョン情報が表示される
Latexmk, John Collins, 29 September 2020. Version 4.70b
```

その場合は追加でインストールしましょう．`tlmgr`を使えば簡単にインストールできます．
管理者としてコマンドプロンプトを開き，以下のコマンドを実行します．

```console
tlmgr install latexmk
```

これで`latexmk`を利用する準備が完了しました．

## latexmkrcの記述

`latexmk`を使ってTeXファイルをコンパイルするには，設定ファイルである`latexmkrc`を記述する必要があります．

`latexmkrc`はPerl言語を使って記述する設定ファイルです．
`latexmkrc`という名前のファイル(拡張子無し)を作成し，コンパイルしたいTeXファイルと同じディレクトリに置きます．

そして，`latexmkrc`に以下の内容を記述します．

```perl
#!/usr/bin/env perl

$latex      = 'uplatex'.
              ' -file-line-error'.
              ' -halt-on-error'.
              ' -no-guess-input-enc'.
              ' -kanji=utf8 -synctex=1'.
              ' -interaction=batchmode'.
              ' %S';
$dvipdf     = 'dvipdfmx %O -o %D %S';
$pdf_mode   = 3;
$max_repeat = 5;
```

この`latexmkrc`は，uplatex+dvipdfmxを使ってTeXファイルをコンパイルする際の設定例です．

`latexmkrc`を記述したら，`latexmk`コマンドでTeXファイルをコンパイルすることができます．

```consol
latexmk hogehoge.tex
```

ただし，コマンドラインからTeX文書をコンパイルすることはあんまり無いです．
多機能エディタであるVSCodeに拡張機能「LaTeX-Workshop」を導入してTeXファイルを編集する方が便利です．

VSCodeのインストール・設定は[[次のページ|install_vscode]]で行います．