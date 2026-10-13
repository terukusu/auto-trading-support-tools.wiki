# Wine を設定

## 概要

Windows アプリを Linux 上で動かすために [Wine](https://www.winehq.org/) というパッケージを設定する。

**通常はこのページの作業は不要です。** 「[自動売買に必要なものをインストール](install_misc)」が以下をすべて自動で行います。

Wine の環境を作り直したい場合も、まずは [インストール](install_misc) をもう一度実行し、`Delete it and reinitialize? ... (y/N)` に `y` と答えるのが簡単です。以下はそれを手動で行う場合の手順です。

* Wine(WineHQ の stable 版、10 系に固定)のインストール
* Wine の環境(`~/.wine`、64bit)の作成
* 日本語フォントの設定

## 手動で作り直す手順

※ 作り直すと `~/.wine` の中の MetaTrader・口座設定・EA はすべて消えます。

1. MetaTrader を止めて、古い環境を消す
```
$ ~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"
$ wineserver -k
$ rm -rf ~/.wine
```

2. 環境を作る(画面を出さずに実行する)
```
$ WINEARCH=win64 WINEDLLOVERRIDES="mscoree=;mshtml=" DISPLAY= wineboot -i
$ wineserver -w
```

* Wine-Mono(.NET)と Wine-Gecko(内蔵 IE)は MetaTrader には不要なので入れません。`WINEDLLOVERRIDES` でインストールの問い合わせを止めています
* エラーメッセージが表示されることがあるが、最後まで終われば問題ない

旧版のこのツールでインストールした環境では `~/.bash_profile` に `export WINEARCH=win32` が残っていて、64bit の環境が使えません。書き換えてから一度ログインし直してください。
```
$ sed -i 's/^export WINEARCH=.*/export WINEARCH=win64/' ~/.bash_profile
$ exit ← 一旦切断して、もう一度 SSH ログインする
```

3. 日本語フォントの設定を追加する
```
$ cat ~/auto-trading-support-tools-master/templates/font_replace.reg >> ~/.wine/user.reg
```

4. 日本語表示を確認する(VNC で GUI に接続した状態で)
```
$ winecfg
```
すると↓のWine設定画面が表示されるので、画面タブを開いて赤○の部分が文字化けしていないことを確かめる。  
<img src="./images/remote8.png" width="480px">  
確認できたら、「OK」をクリックして終了する。

この後は MT4 のインストーラを起動し直して、「[MetaTrader をインストール・設定](install_mt)」の手順でインストールしてください。
```
$ DISPLAY=:1 wine ~/.cache/wine/landprime4setup.exe &
```

---
[Topへ戻る](./Home)
