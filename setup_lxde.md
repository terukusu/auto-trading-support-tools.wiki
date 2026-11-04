# VMにデスクトップ環境であるLXDEを導入する

## 概要
VMにちょっとリッチなデスクトップ環境である[LXDE](https://ja.wikipedia.org/wiki/LXDE)を導入する方法を紹介します。

## 前提
MT4のインストールや各種設定はすでに完了している前提です。

※ このページは 2019 年に書いたもので、2026 年の版では確かめていません。auto-trading-support-tools は 2026 年 11 月からウィンドウマネージャーに IceWM を使っています(以前の wm2 の下では MetaTrader が固まることがあったため)。IceWM でも窓の移動・大きさの変更・切り替えができるので、LXDE を入れる必要はあまりありません。LXDE や Openbox の下で MetaTrader が固まらないかは未確認です。

## 手順
### lxde をVMインスタンスにインストールする
VMインスタンスにSSHログインしたターミナルで以下を実行する。
```
$ sudo apt install lxde
```
途中で、以下のようにどのディスプレイマネージャを使用するか聞かれるので `1. gdm3` を選んでおく（別にどちらでもOK）  
<img src="./images/setup_lxde_1.png" width="280px">  

### VNC Server(ATST標準のGUI) がlxdeを使用するように設定を変更する
1. VMインスタンスにSSHログインしたターミナルで以下を実行して設定ファイルを編集する
```
$  nano  ~/.vnc/xstartup
```
赤波線の部分をこの図の通りに変更する。  
<img src="./images/setup_lxde_2.png" width="380px">  
* xsetroot の行にもし無ければ「`-cursor_name left_ptr`」を追記
* x-window-manager の行の先頭に「#」を付けてコメントアウト
* 最後に `lxsession -s LXDE &` を追記


※ nanoの操作は、文字列選択は shift+↑,↓, カットは ctrl+K, ペーストは ctrl+U, 保存は ctrl+S, 終了は ctrl+X


2. ターミナルで以下を実行して再起動する
```
$  sudo reboot
```


### ローカルマシンからVMインスタンスの GUI に接続する
[VMインスタンスの GUI にリモート接続](./connect_gui) の手順で接続します。  (RDPで接続したい場合は「[WindowsのRDPを使ってVMインスタンスの GUI にリモート接続する](./setup_xrdp)」を参考に設定＆接続してください。)
接続が成功すると以下のうような画面になります。  
<img src="./images/setup_lxde_3.png" width="280px">  

### LXDEの設定をATSTに適した設定に変更する  
VMインスタンスのGUIに接続した上で、以下を行う。

1. スクリーンセイバーオフ。左下メニューから「設定」→「Screensaver」でModeを「Disable Screen Saver」に設定する。  
これを設定しないとデスクトップのスクショレポートが全部スクリーンセーバーのスクショになってしまいます。  
<img src="./images/setup_lxde_4.png" width="280px">

2. Polkit agent オフ。左下メニューから「設定」→「Lxsessionのデフォルトのアプリケーション」→「Core application」で `Polkit agent` の項目を空欄にする。  
これを設定しないと再起動するたびにエラーダイアログが表示されます(特に害は無いですが)。  
<img src="./images/setup_lxde_5.png" width="280px">  

## おまけ
### LXDEは使わず、LXDEの標準ウィンドウマネージャ(Openbox)だけ使う
1. VMインスタンスにSSHログインしたターミナルで以下を実行して設定ファイルを編集する
```
$  nano  ~/.vnc/xstartup
```
x-window-manager の行を有効にして、lxsessionの行をコメントアウトする  
<img src="./images/setup_lxde_6.png" width="380px">    

2. VMのターミナルで以下を実行してOpenboxを選ぶ

```
$ sudo update-alternatives --config x-window-manager
```
次のような選択肢が表示されるので openbox を選ぶ
```
alternative x-window-manager (/usr/bin/x-window-manager を提供) には 3 個の選択肢があります。

  選択肢    パス            優先度  状態
------------------------------------------------------------
* 0            /usr/bin/openbox   90        自動モード
  1            /usr/bin/mutter    60        手動モード
  2            /usr/bin/openbox   90        手動モード
  3            /usr/bin/wm2       20        手動モード

現在の選択 [*] を保持するには <Enter>、さもなければ選択肢の番号のキーを押してください:
```

3. ターミナルで以下を実行してを再起動する
```
$  sudo reboot
```

4. ローカルマシンからVMインスタンスの GUI に接続する  
デスクトップ環境が除外されてOpenboxだけが動いているスッキリしたデスクトップになっているはず  
<img src="./images/setup_lxde_7.png" width="480px">    



### ATST 標準(IceWM)に戻す
`~/.vnc/xstartup` を auto-trading-support-tools の雛形で置き換えて、再起動する
```
$ cp ~/auto-trading-support-tools-master/templates/xstartup ~/.vnc/xstartup
$ sudo reboot
```


---
[Topへ戻る](./Home)
