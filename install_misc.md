# 自動売買に必要なものをインストール

## 概要

まっさらな Google Compute Engine(GCP) の VMインスタンスに、自動売買ソフト MetaTrader4/5 (以下 MT4/5) を動かすのに必要なパッケージをインストールします。

### この手順でインストール・設定されるもの

* 既存パッケージの最新化
* swap 領域の作成
    * マシンのメモリが少なくても動くように
* vncserver + wm2
    * 要するに最小構成のGUI
* wine
    * Linux 上で Windows 用アプリを動かすソフト
    * 10 系に固定してインストールします(11 系では MetaTrader のインストーラが起動しないため)
* MetaTrader4 のインストーラーの起動
    * MT4 のインストールは GUI での操作が必要なためインストーラ起動後は手動で進めなければなりません

## 手順

### インストール中は SSH 接続をもう 1 本開いておく

インストールでは OS のパッケージを最新化します。一部の VPS(特に OpenVZ 系の格安VPS)では、更新中に SSH サーバーが一時的に止まることがあります。スクリプトは毎回 SSH サーバーを復帰させますが、万一に備えて **別のターミナルで SSH ログインしたままにしておいて** ください(命綱)。インストールが終わるまで閉じないこと。

### インストールを実行

auto-trading-support-tools をダウンロード ＆ MetaTraderに必要なものをインストールします。  
VMインスタンスへSSHログインしたターミナル上で以下を実行する。
```
$ eval "$(wget -q -O - https://gist.github.com/terukusu/b21d1672676fc40173ba10f6952a4c18/raw/init_atst.sh)"
```

※ もし上記を実行した時に 「wget: command not found」の様なエラーが出た場合は以下を実行してから再実行してください
```
$ sudo apt install wget
```

### 成功したかどうかを確認

最後に確認結果の一覧が表示されます。**すべて `[ OK ]` で、最後に「Now MetaTrader installer is running on VNC(GUI) !!」が出ていれば成功** です。
```
=====================================================
 Result
=====================================================
[ OK ] wine: wine-10.0
[ OK ] wine prefix: /home/<ユーザー名>/.wine (win64)
[ OK ] VNC: vncserver@:1 is listening on 5901
[ OK ] sshd: listening
[ OK ] MetaTrader installer: running on VNC (DISPLAY=:1, port 5901)
=====================================================
Now MetaTrader installer is running on VNC(GUI) !!
=====================================================
$ exit ← これを打ち込んで一旦切断する。日本語表示等の設定を反映させるため。
```

* `[ NG ]` の行が有る場合や、途中で `[error]` と表示されて止まった場合は失敗です。表示されている理由を確認して対処し、もう一度同じコマンドを実行してください(何度実行しても問題ありません)
    * 例: `MetaTrader installer: exited right after start` → Wine が対応版(10 系)でない
    * 2 回目以降の実行では、ダウンロードしたファイルの上書きを `replace ...? [y]es, [n]o, [A]ll, [N]one, [r]ename:` と聞かれるので `A` を入力してください(`n` だと古いスクリプトのまま動きます)
* `[note] A reboot is recommended` と表示された場合は、MetaTrader で取引していないタイミングで `sudo reboot` してください
* 既に `~/.wine` が有る(MetaTrader をインストール済み)場合は、途中で `Delete it and reinitialize? Installed MetaTrader, account settings and EAs in it will be LOST. (y/N)` と聞かれます
    * そのまま Enter(既定の N)で、消さずにそのまま使います
    * `y` を入力すると作り直します。中の MetaTrader・口座設定・EA はすべて消えるので注意
* 旧版のこのツールでインストールした環境(`~/.wine` が 32bit)を残した場合、入っている MetaTrader はそのまま動きますが、`[ NG ] MetaTrader installer: not started (... is 32-bit ...)` となりインストーラは起動しません(現在の MT4/MT5 インストーラは 64bit 環境が必要なため)。新しく MetaTrader を入れるには、上の質問で `y` を入力して作り直してください
* MetaTrader が起動中の場合は、止めないようにインストールを中止します。`~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"` のように止めてから実行してください


## 参考

### このツールが自動的に更新するファイルやサービス

* root ユーザー の crontab
* ~/.bash_profile
* /etc/apt/apt.conf.d/20auto-upgrades
* /etc/apt/sources.list.d/winehq.list と /etc/apt/keyrings/winehq-archive.gpg(WineHQ リポジトリ)
* /etc/apt/preferences.d/winehq-stable-pin(Wine を 10 系に固定)
* /etc/systemd/system/vncserver@:1.service(既存と内容が違う場合は、元のファイルを `.bak.<日時>` として残して更新)
* apt-daily.timer / apt-daily-upgrade.timer



## 次のステップ
* [VMインスタンスの GUI にリモート接続](connect_gui)

---
[Topへ戻る](./Home)
