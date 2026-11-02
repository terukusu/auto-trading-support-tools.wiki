# スマートフォンでVMインスタンスへSSH接続

## 概要
スマートフォンでVMインスタンスを操作できると、通知を受け取った時にVMインスタンスの状態を確認したり、一時的に自動売買を停止する等、手軽に操作できて何かと便利なので、ここではスマートフォンからVMインスタンスを操作する方法を紹介します。  
設定は面倒ですが、一度設定が終わってしまえば次からは2ステップくらいでVMの操作ができるようになります。

ここでは Android スマホ向けの説明しか書いていませんが、iOSにも類似のアプリは有ると思います。

※ アプリと Google Cloud のコンソールの画面の画像は 2019 年に撮ったものです。今のアプリやコンソールとは見た目や項目名が違うことがあります。手順の流れ(鍵を作る → サーバーに公開鍵を登録する → SSH でつなぎ、ポート転送で VNC につなぐ)は今も同じです。


## 準備
* VMインスタンスのIPアドレスを確認しておく。
    * Google Compute Engine の場合は、[Google Compute Engine のコンソール](https://console.cloud.google.com/compute/instances)の「外部IP」の部分に表示されています。  
<img src="./images/remote35.png" width="250px" />  
    * それ以外の VPS の場合は、VPS サービスから案内された IP アドレスです([一般的なVPSで自動売買環境を構築](./setup_vps) を参照)
* SSH のポート番号を確認しておく。普通は 22 です。[SSH のポートを変えた](./setup_iptables#ssh-のポートを変える)場合(例: 10022)は、その番号を使います。


## 手順
### 必要なアプリのインストール
1. スマートフォン用SSHクライアント [ConnectBot](https://play.google.com/store/apps/details?id=org.connectbot) をインストールする


2. スマートフォン用 [VNC Viewer](https://play.google.com/store/apps/details?id=com.realvnc.viewer.android) をインストールする

### 暗号化鍵の生成
1. ConnectBotを起動し、右上のメニューから「公開鍵管理」→ 画面右上「＋」ボタン と遷移して鍵作成画面を表示する  
<img src="./images/sp_ssh_cb1.png" width="200px" />


2. 鍵作成画面で以下のように入力して「生成」をタップ。画面の指示に従って作成を進める。  
※ パスワードは鍵を守るためのパスワード。好きに決めてOK。  
※ 「ubuntu」 の部分はVMインスタンスにログインするユーザー名と同じにしておくこと  
<img src="./images/sp_ssh_cb3.png" width="200px" />  


3. 生成した鍵を長押しして、表示されたメニューから公開鍵をコピーを選ぶ(後でVMインスタンスに登録するため)  
<img src="./images/sp_ssh_cb4.png" width="200px" />
<img src="./images/sp_ssh_cb5.png" width="200px" />  


### 暗号化鍵をVMインスタンスに設定
生成した鍵でVMインスタンスに接続できるように、VMインスタンス側に鍵(公開鍵)を登録します。
Google Compute Engine の場合と、それ以外の VPS の場合で方法が違います。

#### Google Compute Engine の場合

1. **スマートフォンで**、[Google Compute Engine のコンソール](https://console.cloud.google.com/compute/instances)から VMインスタンスを選択して、詳細画面を表示する。↓この画面(2019 年の画面)  
<img src="./images/sp_ssh_gce1.png" width="200px" />  


2. 右上メニューから「編集」を選択する  
<img src="./images/sp_ssh_gce1_2.png" width="200px" />
<img src="./images/sp_ssh_gce2.png" width="200px" />  


3. 設定画面の一番下の方にある「SSHキーが○個有ります」の部分の「表示して編集する」をタップ  
<img src="./images/sp_ssh_gce3.png" width="200px" />  

4. 先ほどコピーした鍵をコピペする。  
コピペした左にユーザー名が表示されるので VMインスタンスのSSHログインに使っているユーザー名と一致していることを確認すること。  
違っていたら右側のコピペした鍵の最後の<ユーザー名>@tradevm の部分をその場でよしなに編集すればOK  
<img src="./images/sp_ssh_gce4.png" width="200px" />  


5. 設定画面の一番下の「保存」をタップ  
<img src="./images/sp_ssh_gce5.png" width="200px" />  


#### Google Compute Engine 以外の VPS の場合
VPS に公開鍵を登録する画面は無いので、**手元の PC から SSH でつないだ状態で**、サーバーの `~/.ssh/authorized_keys` に公開鍵を 1 行追記します。
([SSH を公開鍵認証のみにしている](./setup_iptables)と、スマートフォンからはパスワードでログインできないため、この方法で登録します)

1. ConnectBot でコピーした公開鍵を、メールやメモアプリなどで手元の PC に送る。  
公開鍵は `ssh-rsa AAAA....(長い英数字)... ubuntu@tradevm` のような 1 行の文字列です。公開鍵は人に見られても問題ありません(秘密鍵はスマートフォンから出ません)。


2. 手元の PC から、いつもどおり VPS に SSH でつなぐ


3. つないだターミナルで以下を実行する。`'` と `'` の間には、手順 1 の公開鍵の 1 行をそのまま貼り付ける(途中で改行しないこと)
```
$ mkdir -p ~/.ssh && chmod 700 ~/.ssh
$ echo 'ssh-rsa AAAA....(貼り付けた公開鍵)... ubuntu@tradevm' >> ~/.ssh/authorized_keys
$ chmod 600 ~/.ssh/authorized_keys
```
* `>>` は追記です。`>` にすると、すでに登録してある PC の鍵が消えて PC から SSH でつなげなくなるので注意
* 登録した鍵は `cat ~/.ssh/authorized_keys` で確認できます。末尾の行が今回の鍵になっていればOK
* ログインするユーザー(普段 PC から SSH でつないでいるユーザー)で実行すること。root で実行すると root 用に登録されてしまいます


### スマートフォンからVMインスタンスへSSHログイン

1. ConnectBotのトップ画面右下の「＋」をタップして「ホスト編集」画面を表示する  
<img src="./images/sp_ssh_cb1_3.png" width="200px" />  


2. ユーザー名、IPアドレス、使用する鍵、を設定する。設定したら、画面上部の「←」をタップしてトップ画面へ。(ニックネームはわかりやすいテキトーな名前でOK)  
<img src="./images/sp_ssh_cb6.png" width="200px" />  
    * SSH のポートを 22 から変えている場合(例: [SSH のポートを変える](./setup_iptables#ssh-のポートを変える) で 10022 にした場合)は、ポートの欄にその番号(例: `10022`)を入れる。ConnectBot の版によっては、アドレスを `<ユーザー名>@<IPアドレス>:10022` の形で入れます


3. トップ画面に作成したホスト設定が表示されているのでそれを長押し。表示されるメニューから「ポート転送の編集」をタップ
<img src="./images/sp_ssh_cb7.png" width="200px" />  


4. 「ポート転送」画面で右下の「+」ボタンをタップ  
<img src="./images/sp_ssh_cb8.png" width="200px" />  


5. 一言一句違わずこの通りに入力する。入力したら「ポート転送の作成」をタップして完了する  
※ 鍵の名前 → `VNC` （これは何でも良い)  
※ タイプ → `ローカル`  
※ ソースポート → `5901`  
※ 転送先 → `localhost:5901`  
<img src="./images/sp_ssh_cb9.png" width="200px" />  


### SSHログインの確認

1. ConnectBotのトップ画面で、作成したホスト(接続先)をタップする  
<img src="./images/sp_ssh_cb10.png" width="200px" />  


2. 鍵のパスワードを聞かれるので、鍵作成の時に設定したパスワードを入力する  
<img src="./images/sp_ssh_cb11.png" width="200px" />  


3. このような画面になったら接続成功。(切断は右上メニューからか exit コマンドで)  
<img src="./images/sp_ssh_cb12.png" width="200px" />  


### GUI接続の確認

1. ConnectBot で VMインスタンスにSSH接続した状態でホーム画面へ移動(バックグラウンドで接続は維持される)


2. VNC Viewer を起動して、右下の「＋」ボタンをタップ  
<img src="./images/sp_ssh_vnc1.png" width="200px" />  


3. Address に 「localhost:5901」、Nameはテキトーに入れて「CREATE」をタップ  
    * VNC サーバーは安全のため VPS の中(localhost)からしかつながらない設定になっています。VPS の IP アドレスを直接入れてもつながりません。ConnectBot の SSH 接続のポート転送(上で設定した `localhost:5901`)を通ってつなぎます。なので ConnectBot で SSH 接続している間だけつながります
<img src="./images/sp_ssh_vnc2.png" width="200px" />  


4. 画面下部の「CONNECT」をタップ  
<img src="./images/sp_ssh_vnc3.png" width="200px" />  


5. パスワードは、インストールの結果表示の `[ OK ] VNC password: ...` に出たもの(自分で `vncpasswd` で変えた場合はそのパスワード)  
<img src="./images/sp_ssh_vnc4.png" width="200px" />  


6. 接続に成功するとこのような画面になる  
<img src="./images/sp_ssh_vnc5.png" width="200px" />  


* VNC Viewer の操作
    * VMインスタンス(PC)の画面を映しているだけなので操作はマウス操作をシミュレートしたものになります
    * スワイプ → カーソル移動
    * 1本指タップ → 左クリック
    * 2本指タップ → 右クリック
    * 画面上部をスワイプ → メニュー表示。キーボード表示、切断など
    * (2019 年時点の VNC Viewer の操作です。版によって違うことがあります)


### VNC のパスワードを変える
auto-trading-support-tools は、新しくインストールしたときに VNC のパスワードを乱数で作り、結果表示に 1 回だけ出します。
忘れたときや、自分で決めたパスワードにしたいときは、次の手順で変えます。

1. VMインスタンスに SSH でつないだターミナルで以下を実行する
```
$ vncpasswd
Password:            ← 新しいパスワードを入れる(画面には表示されない)
Verify:              ← もう一度入れる
Would you like to enter a view-only password (y/n)? n   ← n と答える
```
* VNC のパスワードは先頭の 8 文字までしか使われません。8 文字以内で決めるのが無難です
* 一度変えたパスワードは、インストールのスクリプト(`install_required_for_mt.sh`)を再実行しても変わりません(パスワードのファイル `~/.vnc/passwd` が無いときだけ作るため)


2. MetaTrader が動いていない時に `sudo systemctl restart vncserver@:1` を実行してから、VNC Viewer(PC・スマートフォンとも)でつなぎ直して、新しいパスワードでつながることを確かめる


## 見るだけなら VNC を開かない(doctor.sh / snap.sh)
状態や画面を見るだけなら、ConnectBot などの SSH だけで足ります。VNC を開くのは、手動決済など操作が必要なときだけにしてください(見るだけのつもりで VNC を開き、タップ位置のずれで MetaTrader を閉じてしまう事故を避けるため)。

* 状態を見る: `doctor.sh` で全体を、`mtctl.sh status "Land Prime"` で MetaTrader ごとの稼働を見ます。どちらも読み取りだけです
```
$ ~/auto-trading-support-tools-master/doctor.sh
$ ~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"
```
* 画面を見る: `snap.sh` で VNC の画面を 1 枚撮り、保存したファイルのパスを 1 行表示します(`~/.atst/snap/` に保存。古いものから消します)
```
$ ~/auto-trading-support-tools-master/snap.sh
```
* 撮った画像は、手元の PC から次のように取ってこられます(`<vps>` は `~/.ssh/config` の接続名)。スマートフォンなら、SFTP に対応した SSH アプリ(Termius など)で `~/.atst/snap/` を開き、いちばん新しいファイルを見ます
```
$ scp "<vps>:$(ssh <vps> '~/auto-trading-support-tools-master/snap.sh')" .
```
* **画像には口座番号・残高が写ります。** 人に見せたり、そのまま Issue などに貼ったりしないでください。`snap.sh --line` を付けると LINE にも送りますが、その画像は ImgBB に置かれ、URL を知っていれば誰でも見られます
* 詳しくは [仕様の詳細の「スマホからの日常確認 (doctor.sh / snap.sh)」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#スマホからの日常確認-doctorsh--snapsh) を参照


## 通知を受けたときに最初にすること
LINE で異常の通知を受けたときは、[運用手順(RUNBOOK)の「最初の 3 手」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#最初の-3-手) の順に確認します。

1. SSH でつなぎ、`doctor.sh` を実行して出力を控える(画面を見たいだけなら `snap.sh`)
1. `mtctl.sh status` で MetaTrader の状態を確かめる
1. スマートフォンの MetaTrader アプリ([スマートフォンで口座を操作する](./setup_mobile_mt))で建玉を確かめる

その後は、RUNBOOK の通知の種類ごとの節を見て対処します。

---
[Topへ戻る](./Home)
