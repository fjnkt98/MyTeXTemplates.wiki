# TeXLiveのインストール

## インストーラのダウンロード

[TeXLiveのダウンロードサイト](https://www.tug.org/texlive/acquire-netinstall.html)
から`install-tl-windows.exe`をダウンロードします．

![インストーラのダウンロードリンク](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_download.png)

## インストール作業

### Unpackの実行

ダウンロードした`install-tl-windows.exe`を**管理者として実行**します．ファイルを右クリックしてメニューを表示させましょう．

インストーラを管理者として起動すると，最初に以下のような画面が現れます．

![TeXLiveインストーラ画面1](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_1.png)

ここでは**Unpack only**を選択します．

Unpack onlyを選択すると，インストーラをUnpackするディレクトリを指定する画面が現れます．
ここで指定するディレクトリはどこでも構いませんが，アクセスしやすい場所にすると良いでしょう．ここではダウンロードディレクトリを指定します．

![TeXLiveインストーラ画面2](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_2.png)

nextボタンをクリックすると画面が遷移します．installボタンをクリックすると，インストーラのUnpackが開始します(TeXLive本体がインストールされるわけではありません)．

### インストーラの実行

Unpackが完了すると，指定したディレクトリにフォルダが生成されます．名前は`install-tl-XXXXXXXX`です(XXXXXXXXには年月日が入ります)．
フォルダの中に`install-tl-windows.bat`ファイルがあります．これを**管理者として実行**します．

インストーラが起動して，以下のような画面が現れます．

![TeXLiveインストーラ画面3](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_3.png)

デフォルトの設定だと，TeXLiveに含まれる全てのパッケージをインストールするようになっています．このままでは大量のストレージ(7GB近く)を消費してしまうので，最低限のパッケージだけインストールするようにします．

インストーラの画面から，「高度な設定」をクリックします．

インストール時の設定画面が開くので，以下のように設定します．

1. スキームの変更ボタンをクリックする
2. fullスキームから**minimalスキーム**に変更する

![TeXLiveインストーラ画面4](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_4.png)

これで，最小限のパッケージだけをインストールするような設定にできます．
日本語化パッケージなども除外してしまいますが，後からインストールすれば良いので問題ありません．

画面右側のオプションは，デフォルトのままにしておくのが良いと思われます．
Web上の記事によってはいくつかのオプションを無効にするよう書かれていマスが，![TeXLive2020ガイド](https://wtsnjp.com/pdf/texlive-ja.pdf)を見る限り，各オプションは無効にするべきではないでしょう．

ただし，TeXWorksが欲しい場合は「TeXWorksをインストール」のチェックをONにしておきましょう．TeXWorksは非モダンなエディタで，常用するものではありませんが，動作確認をするのに役立つかもしれません．

必要な設定を済ませたら，右下の「インストール」ボタンをクリックします．TeXLive本体のインストールが開始されます．

ネットワーク環境にもよりますが，スキームをminimalに設定したので，インストール自体にはそれほど時間は掛からないかと思います．

インストールが完了すると，Windowsメニューに「TeXLive」が追加されます．
