# VSCodeのインストールと環境設定

ここではLaTeXエディタとして，Microsoftの[VSCode](https://code.visualstudio.com/)(Visual Studio Code)を利用します．  
VSCodeをLaTeXエディタとして使用するには，VSCode本体及び[LaTeX-Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)拡張機能が必要となります．
この記事ではこれらのインストール手順と，各種設定の方法について解説します．

尚，Windows10上で環境構築を行うこととします．

## VSCodeのインストール

インストーラを[公式サイト](https://code.visualstudio.com/)からダウンロードして実行するだけでインストールを行うことができます．
特別つまずくような要素は無い上，ネット上に解説記事が沢山あるので困ることは無いと思われます．

## LaTeX-Workshop拡張機能のインストール

VSCodeの各種拡張機能は，VSCodeのサイドバーの拡張機能メニューからインストール作業を行うことができます．

![拡張機能のインストール1](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/vscode_extention_1.png)

検索欄に「latex」とでも入力すれば一番上にLaTeX-Workshopが出てくるはずです．  
「install」ボタンをクリックしてインストールしましょう(画像では既にインストールした状態です)．

インストール完了後，VSCodeの再起動を促される場合があります．その際はVSCodeを再起動しましょう．

![拡張機能のインストール2](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/vscode_extention_2.png)

## LaTeX Workshopのための設定

拡張機能をインストールしただけでは，VSCode上でTeX文書をコンパイルすることはできません．コンパイルを行うには，LaTeXのコンパイルに使用するツールやレシピの設定を，VSCodeの設定ファイルに追記しなければなりません．

`Ctrl+,`(Ctrlキーとカンマを同時押し)によってVSCodeの設定を開くことができます．それから，右上のアイコンをクリックして設定ファイル(JSON形式)を開きます．
LaTeX Workshopのコンパイル設定はJSONファイルに追記する形でしか行うことができません．

![拡張機能の設定](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/vscode_extention_3.png)

開いたJSONファイルに，以下の内容を**追記**します．
追記する場所は，ファイルの末尾ではなく，一番外側の波括弧の中です．最初からあるいくつかの項目の次に追記します．
尚，以下の内容を追記する場合は，最初からある項目の末尾にカンマを入力してから行います(これはJSONの記述ルールです)．

```json
"latex-workshop.latex.tools": [
  {
    "name": "latexmk",
    "command": "latexmk",
    "args": [
        "-interaction=batchmode",
        "%DOC%"
    ],
  }
],
"latex-workshop.latex.recipes": [
  {
    "name": "latexmk ",
    "tools": [
      "latexmk"
    ]
  }
],
"latex-workshop.view.pdf.viewer": "tab",
"latex-workshop.latex.clean.fileTypes": [
  "*.aux", "*.bbl", "*.blg", "*.idx", "*.ind", "*.lof", "*.lot", "*.out", "*.toc", "*.acn", "*.acr", "*.alg", "*.glg", "*.glo", "*.gls", "*.ist", "*.fls", "*.log", "*.fdb_latexmk", "*.synctex.gz", "_minted*", "*.nav", "*.snm", "*.vrb",
],
"latex-workshop.latex.autoClean.run": "never",
"latex-workshop.latex.autoBuild.run": "never",
"[latex]": {
  "editor.formatOnPaste": false,
  "editor.formatOnSave": false,
  "editor.suggestSelection": "recentlyUsedByPrefix",
  "editor.tabSize": 2,
}
```

この設定により，`latexmk`を使用したuplatex+dvipdfmxエンジンによるコンパイルが可能になります．

LaTeX Workshopでは，コンパイルに使うツール及びそれに与えるオプションを設定する`latex-workshop.latex.tools`と，`tools`を使ってコンパイルを行うシーケンスを設定する`latex-workshop.latex.recipes`の2つの項目を設定する必要があります．

上の例では`latex-workshop.latex.tools`にて`latexmk`を使用したコンパイルの設定を行っています．設定したツールには「`latexmk`」という名前を付けています．

また，`latex-workshop.latex.recipes`では単純に，`tools`で設定したツールを1回だけ使ってコンパイルするように設定しています．レシピの名前はツールと同様，「`latexmk`」にしています．

## コンパイルを行う

設定が完了したので，早速コンパイルを行ってみましょう．適当な`.tex`ファイルを開きます．

`.tex`ファイルを開いた状態で，`Ctrl+Shift+p`を押してVSCodeのコマンドパレットを開きます．  
コマンドパレットに「latex」と入力すると，LaTeX Workshopのコマンドの候補が表示されるので，その中の「Build with recipes」を選択し，先ほど設定したレシピ(`latexmk`)を選択します．

![コンパイル](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/vscode_compile.png)

設定が適切にされていれば，コンパイルが行われ，中間ファイルやPDFファイルが生成されます．

もしくは，バージョン8.12.0から追加されたビルドアイコンをクリックすることでもコンパイルを実行することができます．
この場合は，`latex-workshop.latex.recipes`に設定したレシピのうち，一番上に設定したレシピが実行されます．

![ビルドアイコンによるビルド](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/latex_workshop_build_icon.png)

PDFファイルのプレビューもvSCode内で行うことができます．画面右上のプレビューボタンをクリックすると，画面が分割され，右側のタブにPDFが表示されます．

![プレビュー](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/vscode_preview_pdf.png)
