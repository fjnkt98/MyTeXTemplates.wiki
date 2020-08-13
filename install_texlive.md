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

デフォルトの設定だと，TeXLiveに含まれる全てのパッケージをインストールするようになっています．このままでは大量のストレージ(7GB近く)を消費してしまうので，インストールするパッケージを選別します．

インストーラの画面から，「高度な設定」をクリックします．

インストール時の設定画面が開くので，まずはスキームを選びます．

1. 画面左下のスキームの「変更」ボタンをクリックする
2. fullスキームから**basicスキーム**に変更する

![TeXLiveインストーラ画面4](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_4.png)

次に，インストールするコレクションを決めます．

3. 追加コレクションの数の「カスタマイズ」ボタンをクリックする
4. 言語の内「日本語」と「英語・米語」のチェックをONにする
5. ほかのコレクションの内，「LaTeX基本パッケージ」「LaTeX推奨パッケージ」「Windows専用プログラム」「必須プログラムとファイル」「数学，自然科学，計算機科学パッケージ」のチェックをONにする

![TeXLiveインストーラ画面5](https://github.com/fjnkt98/MyTeXTemplates/wiki/images/texlive_installer_5.png)

※ 画像ではLuaTeXパッケージのチェックをONにしていますが，LuaLaTeXを使用する予定が無いならOFFにしたままで大丈夫です．

画面右側のオプションは，デフォルトのままにしておくのが良いと思われます．
Web上の記事によってはいくつかのオプションを無効にするよう書かれていますが，[TeXLive2020ガイド](https://wtsnjp.com/pdf/texlive-ja.pdf)を見る限り，各オプションは無効にするべきではないでしょう．

ただし，TeXWorksが欲しい場合は「TeXWorksをインストール」のチェックをONにしておきましょう．TeXWorksは非モダンなエディタで，常用するものではありませんが，動作確認をするのに役立つかもしれません．

必要な設定を済ませたら，右下の「インストール」ボタンをクリックします．TeXLive本体のインストールが開始されます．

ネットワーク環境にもよりますが，インストールには結構時間がかかります．気長に待ちましょう．

インストールが完了すると，Windowsメニューに「TeXLive」が追加されます．

## 日本語化および各種パッケージの追加インストール

ここまでで，TeXLive本体のインストールが完了しました．  
しかし，インストールしたのは**最低限の**TeXLiveです．日本語の文書を作成するためには，追加でいくつかのパッケージをインストールする必要があります．

TeXLiveには，パッケージを管理するためのソフトウェア「tlmgr」が付属しています．これを使って，パッケージをインストールしたり，アップデートしたりすることができます．

早速tlmgrを使ってパッケージをインストールしましょう．tlmgrはGUIアプリからも使用することができますが，今回はコマンドプロンプトから操作します．

### コマンドプロンプトを使用したtlmgrの利用

コマンドプロントを開きます．場合によっては管理者として開く必要があるかもしれません．

最初に，tlmgrコマンドが実行できるかテストします．次のコマンドを実行します．

```console
tlmgr update --self --all
```

このコマンドはtlmgr自身のバージョンをアップデートするコマンドです．このコマンドを実行した際，以下のようなエラーが出るならば，管理者として実行する必要があります．

```console
tlmgr.pl: package repository http://ftp.jaist.ac.jp/pub/CTAN/systems/texlive/tlnet (not verified: gpg unavailable)
You don't have permission to change the installation in any way,
specifically, the directory C:/texlive/2020/tlpkg/ is not writable.
Please run this program as administrator, or contact your local admin.
tlmgr.pl: An error has occurred. See above messages. Exiting.
```

### パッケージのインストール

