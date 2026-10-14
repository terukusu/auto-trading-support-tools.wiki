# 再起動やMT4/5の監視を設定

## 概要
自動売買で検知しなければならないことは、何をおいても以下の ３つ。ここでは1、2の検知を設定します。
1. 意図しないVMインスタンスの再起動
1. MetaTrader のクラッシュ
1. VMインスタンスやネットワークのダウン
    * これについては「[外側からの監視の設定](./setup_heartbeat)」を参照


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
* 毎朝8時半にデスクトップ等のVMインスタンスの様子を画像で通知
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
VMインスタンスへSSHログインしたターミナルで `~/.atst/config` を開き、**ファイルの末尾に** 次の 1 行を追記してください。
```
ATST_TARGETS=('Land Prime')
```

* 「Land Prime」の部分は MT4/5 をインストールしたフォルダ名の先頭の一部(前方一致)。複数指定もできます。例: `ATST_TARGETS=('Land Prime' 'MetaTrader 5' 'MetaTrader 4')`
* 先頭や途中に書くと、書き間違えたときにそれより後の設定(LINE の設定など)が読まれず、通知も届かなくなります。必ず末尾に書いてください。
* 未設定のままだと、LINE に「監視対象が設定されていません」と通知が届き、再起動時の MT4/5 の自動起動も動きません。

※ 以前のバージョンで cron を設定した場合(`TARGET=` や `wrapper.sh` の行がある crontab)も、そのまま動きます。新しい形式へ移行する場合は [README の「既存の crontab からの移行」](https://github.com/terukusu/auto-trading-support-tools#既存の-crontab-からの移行) を参照してください。


### 監視が機能しているか確認する

#### 再起動検知を確認する

再起動検知が機能しているかを確認するために再起動を行う。
VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ sudo reboot
```

再起動が始まりSSHは自動切断される。
しばらくしたら再起動を検知した旨が LINE に届く  
<img src="./images/remote24.png" width="280px">  


#### MetaTrader のクラッシュ検知を確認する
もういちどVMインスタンスへSSHログインしてターミナルから以下を実行
```
$  ~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"
```
↓ 実行結果。今はMetaTraderが動いているはずなので、このように一覧に表示されるはず。
```
status=running, pid=1257, name=Land Prime
```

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
status=stopped, pid= -, name=Land Prime
```


1分毎に MetaTrader が動いているかチェックされるので、1分程度で  MetaTrader が動いていない旨の通知がLINEに届く(同じ回の通知をまとめて送るため、数十秒遅れることがある)  
<img src="./images/remote29.png" width="280px">  


確認が終わったらまたMetaTraderを起動しておく。一分程度で MetaTrader 再開の通知が来ます。
```
~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```


## 次のステップ
* [自動売買を開始する](./setup_ea)

---
[Topへ戻る](./Home)
