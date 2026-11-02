# 再起動やMT4/5の監視を設定

## 概要
自動売買で検知しなければならないことは、何をおいても以下の ３つ。ここでは1、2の検知を設定します。
1. 意図しないVMインスタンスの再起動
1. MetaTrader のクラッシュ
1. VMインスタンスやネットワークのダウン
    * これについては「[外側からの監視(ハートビート)を設定](./setup_heartbeat)」で設定します


加えて、以下の３つもここで設定します
* 定時連絡。毎日サーバーから「可動OK!」と通知を送ってもらう
* セキュリティアップデートやソフトウェアアップデートが利用可能になったら通知
* 再起動時に自動的にMT4/5を起動


## 手順
### 定期的に確認を行う設定をする  
VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/setup_cron.sh
```

この設定をすると以下の定期的なチェックがスケジュールされます(毎分のチェックは `check_all.sh` の 1 行がまとめて実行します)
* 1分毎に再起動したかどうかを確認
* 1分毎に MetaTrader がクラッシュしていないかどうかを確認
* 毎朝8時半に値動き・スプレッドの定期レポート(文字要約。ImgBB の API キーがあればグラフの画像も付く)
* 毎朝9時に「サーバー可動OK！」という定時通知
* 毎朝9時に更新可能なパッケージが有るか確認
* VMインスタンスの再起動時に MetaTrader を自動起動


正しく設定されたかを確認  
VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ crontab -l
```

↓この様に表示されればOK
```
MAILTO=""
PATH="/path/to/the/atst_home:/bin:/usr/bin:/usr/local/bin" ← /path/to/the... の部分は大抵 /home/<ユーザー名>/auto-trading..... となっているはず

0 9 * * * check_daily.sh
* * * * * check_all.sh

@reboot    run_with_targets.sh mtctl.sh start
30 6 * * * run_with_targets.sh truncate_monitoring.sh
30 8 * * * run_with_targets.sh report_image.sh
```


### 監視する MetaTrader を設定ファイルに書く
監視する MetaTrader の名前は、crontab ではなく `~/.atst/config` に書きます。
VMインスタンスへSSHログインしたターミナルで `~/.atst/config` を開き、**ファイルの末尾にある** 次の行を、インストールした MetaTrader に合わせて書き換えてください(行が無い古い config の場合は、末尾に追記してください)。
```
ATST_TARGETS=('Land Prime')
```

* 「Land Prime」の部分は MT4/5 をインストールしたフォルダ名の先頭の一部(前方一致)。複数指定もできます。例: `ATST_TARGETS=('Land Prime' 'MetaTrader 5' 'MetaTrader 4')`
* 先頭や途中に書くと、書き間違えたときにそれより後の設定(LINE の設定など)が読まれず、通知も届かなくなります。必ず末尾に書いてください。
* 未設定のままだと、LINE に「監視対象が設定されていません」と通知が届き、再起動時の MT4/5 の自動起動も動きません。

* `~/.atst/config` の書き方(値だけを読む宣言形式で書く方法など)は [仕様の詳細の「~/.atst/config の書き方」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#atstconfig-の書き方) を参照してください。

※ 以前のバージョンの crontab(`TARGET=` や `wrapper.sh` の行がある旧形式)は使わないでください。旧形式の行がある場合は、`setup_cron.sh` を実行して「Overwrite it? (Y/n)」に `Y` と答えると新しい形式に移行できます(元の crontab は `~/.atst/crontab.bak.<日時>` に退避されます)。詳しくは [仕様の詳細の「既存の crontab からの移行」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#既存の-crontab-からの移行) を参照してください。


### 設定を診断する
設定が合っているかを `doctor.sh` で確かめます。読み取り専用で、何も変更しません。
```
$ ~/auto-trading-support-tools-master/doctor.sh
```
* `NG` の行があれば、その行の内容を直します(例: `target` の行が NG なら `ATST_TARGETS` の名前、`crontab -l` の行が NG なら crontab)
* 監視用の EA はまだ設定していないので、この時点では `ea` / `csv` の行が `NG` になることがあります。[ポジション新規／決済、価格、スプレッド、Pingの異常検知を設定](./setup_monitoring2) の後にもう一度実行してください
* 見る項目は [仕様の詳細の「自己診断 (doctor.sh)」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#自己診断-doctorsh) を参照


### 監視が機能しているか確認する

#### 再起動検知を確認する

再起動検知が機能しているかを確認するために再起動を行う。
VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ sudo reboot
```

再起動が始まりSSHは自動切断される。
しばらくしたら再起動を検知した旨が LINE に届く(【】の中はサーバーのホスト名)
```
【tradevm】サーバーの再起動を検出しました。再起動日時: 2026-10-31 03:06:38
```


#### MetaTrader のクラッシュ検知を確認する
もういちどVMインスタンスへSSHログインしてターミナルから以下を実行
```
$  ~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"
```
↓ 実行結果。今はMetaTraderが動いているはずなので、このように一覧に表示されるはず。
```
status=running, pid=1257, name=Land Prime (WINEPREFIX=/home/<ユーザー名>/.wine)
```
* 末尾の `(WINEPREFIX=...)` は、どの Wine の環境で探したかを表します。`doctor.sh` の `WINEPREFIX` の行の `cron=` と同じ場所であることを確かめてください(doctor.sh はホームを `~` で表示します。違うと、動いているのに `stopped` と表示されることがあります)

以下を実行して MetaTrader を終了する。
```
~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"
```


MetaTrader が終了していることを確認する。
```
~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"
```
↓ 実行結果。status=stopped となり終了していることを確認する。
```
status=stopped, pid= -, name=Land Prime (WINEPREFIX=/home/<ユーザー名>/.wine)
```


1分毎に MetaTrader が動いているかチェックされるので、1分程度で  MetaTrader が動いていない旨の通知がLINEに届く(同じ回の通知をまとめて送るため、数十秒遅れることがある)
```
【tradevm】【発生】MetaTraderプロセスが動作していません: Land Prime
```
* 最後の監視データに建玉があれば、末尾に「建玉 2 件（3 分前の監視データ。MT4 は待機注文を含みます）」のように件数が付きます


確認が終わったらまたMetaTraderを起動しておく。一分程度で MetaTrader 再開の通知が来ます。
```
~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```

* MetaTrader が止まったまま直らないと、【発生】の通知から 30 分 / 2 時間 / 12 時間後に「【継続中 30 分】MetaTraderプロセスが動作していません: ...」のように再通知が届きます。間隔は `~/.atst/config` の `ATST_ALERT_REMIND_MINUTES` で変えられます([仕様の詳細の「毎分の監視 (check_all.sh) の動き」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#毎分の監視-check_allsh-の動き))
* 通知を受けたときの確認と復旧の手順は、通知の種類ごとに [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md) にまとめてあります


### 自己修復(任意・既定 OFF)
MetaTrader が落ちたときや固まったときに、自動で起動・再起動する「自己修復」の機能があります。**既定は OFF** で、`~/.atst/self_heal.enabled` というファイルを置いたときだけ動きます。
```
$ touch ~/.atst/self_heal.enabled && chmod 600 ~/.atst/self_heal.enabled   ← 有効にする
$ rm ~/.atst/self_heal.enabled                                              ← 無効にする
```
* 有効にすると、上の「クラッシュ検知を確認する」で MetaTrader を止めても起動し直されます。メンテナンスなどで MetaTrader を手で止めるときは、先に無効にしてください
* 動く条件・回数の上限・届く通知・実弾口座で使う前の注意は、[仕様の詳細の「自己修復 (opt-in、既定 OFF)」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#自己修復-opt-in既定-off) を読んでから有効にしてください


## 次のステップ
* [自動売買を開始する](./setup_ea)

---
[Topへ戻る](./Home)
