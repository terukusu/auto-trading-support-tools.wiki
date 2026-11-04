# VMインスタンスの GUI にリモート接続

## 概要
手元のPCからVMインスタンスのGUI画面に接続して操作します。

## 手順

### VMインスタンスへSSHログイン
「[自動売買に必要なものをインストール](install_misc) 」までが終わっている前提です。

ターミナルでVMインスタンスへSSHログイン
```
$ gcloud compute ssh --ssh-flag="-L 5901:localhost:5901" <ユーザー名>@tradevm ← これはローカルマシンで実行
```

※ GUIを使用する場合は「--ssh-flag="-L 5901:localhost:5901"」をつけて接続する必要が有ります。

Google Cloud 以外の一般的な VPS の場合は、ssh コマンドに `-L 5901:localhost:5901` を付けて接続します。
```
$ ssh -L 5901:localhost:5901 <ユーザー名>@<IPアドレス> ← これはローカルマシンで実行
or
$ ssh -p <ポート> -L 5901:localhost:5901 <ユーザー名>@<IPアドレス> ← ポートが22じゃない場合
```

* VNC サーバーは安全のため VPS の外からは直接つながらない設定(localhost のみ)になっています。必ずこの SSH 経由(ポート転送)で接続してください

以下を実行してGUIが起動していることを確認する。
```
$ ~/auto-trading-support-tools-master/vnc_status.sh

↓ 実行結果。「DISPLAY :1」 がこのように一覧に表示されていればOK
VNC Server is running at DISPLAY :1, pid=21696
```


この段階でVMインスタンスのGUIに接続できるようになっています。↑のSSH接続がキープしている間は接続可能です。


### ローカルマシンからリモート接続ソフトでVMへ接続

Mac なら画面右上の「虫めがねアイコン」→「画面共有.app」と入力し画面共有を起動。 Winなら[VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)をインストールしてそれを起動。
<img src="./images/remote1.png" width="480px">  

* もしくは Mac の Finder のメニューバーから 「移動」 → 「サーバーへ接続」 で、 `vnc://localhost:5901` と入力する
* もしくは [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)をインストールしてそれを起動
    * VNCViewer は Mac 版も有り。画面共有.appより使いやすい


接続先に `localhost:5901` と入力して、「接続」をクリック  
<img src="./images/remote2.png" width="480px">


パスワードに、インストールの結果表示の `[ OK ] VNC password: ...` の行に出た 8 文字を入力して、「接続」をクリック  
<img src="./images/remote3.png" width="480px">

* 以前の版のような決まった初期パスワード(123123)はありません。新しくインストールしたときに乱数で作ります
* 控え忘れたときは、SSH でつないだターミナルで `vncpasswd` を実行して設定し直し、MetaTrader が動いていない時に `sudo systemctl restart vncserver@:1` を実行します


接続がうまくいけばこのようにVMインスタンスの画面が表示される。  
<img src="./images/mt_install_1.png" width="640px">

今回は「[自動売買に必要なものをインストール](install_misc)」の手順で起動された MT4 のインストーラが表示されている。

* 画面は 1024×640 です。窓はタイトルバーで動かせ、辺や角をつかんで大きさを変えられます
* 画面の下はタスクバーです。MetaTrader を 2 つ以上動かしているときは、タスクバーのボタンで切り替えます


※ 切断するときはこの画面共有.app(or VNC Viewer)のウィンドウを閉じればOK。


## 次のステップ
* [MetaTrader をインストール・設定](install_mt)

---
[Topへ戻る](./Home)
