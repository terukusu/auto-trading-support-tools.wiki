# ポジション新規／決済、価格、スプレッド、Pingの異常検知を設定

## 概要
[再起動やMT4/5の監視を設定](./setup_monitoring) ではVMインスタンスやMetaTraderが動き続けているかという、
どちらかというとインフラ寄りの部分の監視を設定しましたが、
ここではポジション、値動き、スプレッド、PingといったMetaTraderの内側の監視を設定します。


* ポジションの新規建て、決済の検知
* スプレッド異常の検知
* 急激な値動きの検知
* MetaTrader ⇔ ブローカー間のPing値異常の検知


※ いまのところMT4とMT5のヘッジモードにしか対応していませんがが、近々MT5の非ヘッジモードにも対応したいと思います。

## 手順
### MetaTrader内部の情報をファイルに書き出すEAを可動させる  
1. VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/setup_monitoring_ea.sh
```


2. MetaTrader の左上の「気配値表示」から通貨ペアを右クリック→「チャートを表示」を選んで、もう一つチャートを表示する。
売買用のチャートと同じ通貨ペア同じ時間枠にしておくのがオススメ。


3. MetaTrader の左中段の「ナビゲーター」→ 「エキスパート」を右クリック →「更新」を選ぶ


4. 「エキスパート」から「TerminalMonitoring」を右クリック→「チャートに表示」を選ぶ。
設定ダイアログが表示されるが、今は何も設定しなくてOK。


5. これで「2.」で表示したチャートに TerminalMonitoring が設定され、データファイルにモニタリングデータを書き出している状態。


<img src="./images/monitoring2.png" width="380px">  


移行、何か異常を検知したり、ポジションの新規や決済が有れば通知されます。


↓ crontab でいうとこの辺りがこの監視を担当しています
```
# start MetaTrader automatically at boot time
@reboot   "$ATST_HOME/mtctl.sh" start         land-fx

0 9 * * * "$ATST_HOME/check_daily.sh"
* * * * * "$ATST_HOME/check_reboot.sh"

30 6 * * * "$ATST_HOME/truncate_monitoring.sh" land-fx
30 8 * * * "$ATST_HOME/image_report.sh"        land-fx
*  * * * * "$ATST_HOME/check_monitoring.sh"    land-fx ← モニタリングデータ書き出しが継続しているか
*  * * * * "$ATST_HOME/check_order.sh"         land-fx ← ポジションの新規・決済
*  * * * * "$ATST_HOME/check_process.sh"       land-fx
*  * * * * "$ATST_HOME/check_ping.sh"          land-fx ← Ping 異常
*  * * * * "$ATST_HOME/check_price.sh"         land-fx ← 値動き異常
*  * * * * "$ATST_HOME/check_spread.sh"        land-fx ← スプレッド異常
```


# 次のステップ
* [外側からの監視の設定](./setup_stackdriver)
