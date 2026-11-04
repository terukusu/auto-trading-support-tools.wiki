# 自動売買に必要なものをインストール

## 概要

まっさらな Google Compute Engine(GCP) の VMインスタンスに、自動売買ソフト MetaTrader4/5 (以下 MT4/5) を動かすのに必要なパッケージをインストールします。

### この手順でインストール・設定されるもの

* 既存パッケージの最新化
* swap 領域の作成
    * マシンのメモリが少なくても動くように
* vncserver
    * 要するに最小構成のGUI。窓を動かしたり切り替えたりするソフト(ウィンドウマネージャー)は軽い IceWM を使います(以前使っていた wm2 の下では MetaTrader が固まることがあったため)
    * VNC のパスワードはインストール時に乱数で作り、最後の結果表示に 1 回だけ出します(下の「成功したかどうかを確認」)
* wine
    * Linux 上で Windows 用アプリを動かすソフト
    * 10 系に固定してインストールします(11 系では MetaTrader のインストーラが起動しないため)
    * WineHQ の署名鍵は、スクリプトに書いた公式鍵の fingerprint と一致したときだけ登録します(一致しないときは `[error]` で止まります)
* MetaTrader4 のインストーラーの起動
    * MT4 のインストールは GUI での操作が必要なためインストーラ起動後は手動で進めなければなりません

## 手順

### インストール中は SSH 接続をもう 1 本開いておく

インストールでは OS のパッケージを最新化します。一部の VPS(特に OpenVZ 系の格安VPS)では、更新中に SSH サーバーが一時的に止まることがあります。スクリプトは毎回 SSH サーバーを復帰させますが、万一に備えて **別のターミナルで SSH ログインしたままにしておいて** ください(命綱)。インストールが終わるまで閉じないこと。

### インストールを実行

auto-trading-support-tools をダウンロード ＆ MetaTraderに必要なものをインストールします。  
VMインスタンスへSSHログインしたターミナル上で以下を実行する。
```
$ wget -q -O init_atst.sh https://gist.github.com/terukusu/b21d1672676fc40173ba10f6952a4c18/raw/init_atst.sh
$ bash init_atst.sh
```

* `init_atst.sh` は、リリース版(git tag)の zip をダウンロードし、スクリプトに埋め込まれた sha256 と一致したときだけ展開して、インストールを始めます。一致しない・ダウンロードできないときは `[error]` を出して、何も展開せずに止まります
    * 展開先は今までどおり `~/auto-trading-support-tools-master/` です
    * 詳しくは [仕様の詳細の「導入スクリプトの配布について」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#導入スクリプトの配布について) を参照
* 以前の手順の `eval "$(wget ... init_atst.sh)"` は使わないでください。上のようにファイルに保存してから `bash` で実行します

※ もし上記を実行した時に 「wget: command not found」の様なエラーが出た場合は以下を実行してから再実行してください
```
$ sudo apt install wget
```

#### Wine の Z: ドライブを外して導入する(任意・試験的)
Wine は標準では、Windows のプログラム(MetaTrader や EA)から Linux の `/` 全体が `Z:` ドライブとして見えます。新しく導入するときに次のように実行すると、`Z:` ドライブを外します。
```
$ ATST_INSTALL_NO_ZDRIVE=1 bash init_atst.sh
```
* 成功すると、結果の一覧に `[ OK ] wine Z: drive: removed` が出ます
* 見えにくくするだけの緩和策で、隔離ではありません。既定では外しません。詳しくは [仕様の詳細の「導入で入るもの・設定されるもの」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#導入で入るもの設定されるもの) の wine の項と、MetaTrader を動かすユーザーを分ける構成例 [docs/MT_USER_SEPARATION.md](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/MT_USER_SEPARATION.md) を参照

### 成功したかどうかを確認

最後に確認結果の一覧が表示されます。**すべて `[ OK ]` で、最後に「Now MetaTrader installer is running on VNC(GUI) !!」が出ていれば成功** です。
```
=====================================================
 Result
=====================================================
[ OK ] wine: wine-10.0
[ OK ] wine prefix: /home/<ユーザー名>/.wine (win64)
[ OK ] VNC: vncserver@:1 is listening on 5901
[ OK ] VNC password: xxxxxxxx (generated now and shown only this once; note it. To change: vncpasswd)
[ OK ] sshd: listening
[ OK ] MetaTrader installer: running on VNC (DISPLAY=:1, port 5901)
=====================================================
Now MetaTrader installer is running on VNC(GUI) !!
=====================================================
$ exit ← これを打ち込んで一旦切断する。日本語表示等の設定を反映させるため。
```

* **`[ OK ] VNC password:` の行の 8 文字が、GUI に接続するときの VNC のパスワードです。表示されるのはこの 1 回だけなので、必ず控えてください**
    * パスワードは新しくインストールしたときに乱数で作ります(決まった初期パスワードはありません)。既に `~/.vnc/passwd` がある環境(再実行を含む)では変えず、`[ OK ] VNC password: unchanged ...` と表示されます
    * 控え忘れたときは、`vncpasswd` で設定し直し、MetaTrader が動いていない時に `sudo systemctl restart vncserver@:1` を実行します
    * インストールの出力を `| tee` などでファイルに保存すると、パスワードもそこに残るので注意
* 途中に `MetaTrader installer sha256: ...` と表示されます。どの版のインストーラを入れたかの記録用です(照合はしません)
* `[ NG ]` の行が有る場合や、途中で `[error]` と表示されて止まった場合は失敗です。表示されている理由を確認して対処し、もう一度同じコマンドを実行してください(何度実行しても問題ありません)
    * 例: `MetaTrader installer: exited right after start` → Wine が対応版(10 系)でない
    * 再実行すると、ツールは `init_atst.sh` が指すリリース版で上書きされます
* `[note] A reboot is recommended` と表示された場合は、MetaTrader で取引していないタイミングで `sudo reboot` してください
* 既に `~/.wine` が有る(MetaTrader をインストール済み)場合は、途中で `Delete it and reinitialize? Installed MetaTrader, account settings and EAs in it will be LOST. (y/N)` と聞かれます
    * そのまま Enter(既定の N)で、消さずにそのまま使います
    * `y` を入力すると作り直します。中の MetaTrader・口座設定・EA はすべて消えるので注意
* 旧版のこのツールでインストールした環境(`~/.wine` が 32bit)を残した場合、入っている MetaTrader はそのまま動きますが、`[ NG ] MetaTrader installer: not started (... is 32-bit ...)` となりインストーラは起動しません(現在の MT4/MT5 インストーラは 64bit 環境が必要なため)。新しく MetaTrader を入れるには、上の質問で `y` を入力して作り直してください
* MetaTrader が起動中の場合は、止めないようにインストールを中止します。`~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"` のように止めてから実行してください


## 参考

### インストールした後の確認
インストールや設定が合っているか確かめたいときは、`doctor.sh` で診断できます。読み取り専用で、何も変更しません。
```
$ ~/auto-trading-support-tools-master/doctor.sh
```
* 各行は `OK` / `NG` / `--` で始まります。LINE や監視(cron)をまだ設定していない段階では、それらの行は `NG` や `--` になります。すべての手順が終わった後にもう一度実行してください
* 見る項目は [仕様の詳細の「自己診断 (doctor.sh)」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#自己診断-doctorsh) を参照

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
