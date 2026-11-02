# 通知内容のサンプル

※ 以下は通知 1 件ごとの例です。`check_all.sh` で監視している場合、同じ回(1 分ごとの実行)に起きた通知は 1 通にまとめて届きます。【ホスト名】は先頭に 1 つだけ付き、通知の間は空行です。まとめた例は[末尾](#同じ回の通知がまとまったとき)を参照してください。約定の通知はまとめずにその場で届きます。

※ 異常の通知を受けたときの確認と復旧の手順は、通知の種類ごとに [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md) にまとめてあります。各サンプルの下のリンクから該当する節を開けます。まずは [最初の 3 手](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#最初の-3-手)(`doctor.sh` の実行、MetaTrader の状態の確認、スマートフォンでの建玉の確認)を行ってください。

#### MetaTrader のクラッシュを検知したとき  
```
【tradevm】【発生】MetaTraderプロセスが動作していません: land-fx
【tradevm】【復帰】MetaTraderプロセスが再開しました: land-fx
```
* 確認と復旧の手順: [RUNBOOK の PROCESS_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-process)


#### 異常が続いているとき(継続中の再通知)
MetaTrader のプロセス停止・モニタリングデータの停止・ティック途絶・取引できない状態・証拠金維持率の低下・毎分の監視の停止が直らないまま続くと、【発生】の通知から 30 分 / 2 時間 / 12 時間後に、同じ文面で 1 回ずつ再通知が届きます(1 件の異常につき最大 3 通)。
```
【tradevm】【継続中 30 分】MetaTraderプロセスが動作していません: land-fx
【tradevm】【継続中 2 時間】MetaTraderプロセスが動作していません: land-fx
【tradevm】【継続中 12 時間】MetaTraderプロセスが動作していません: land-fx
```
* 値動き・スプレッド・Ping の異常は再通知しません
* 間隔は `~/.atst/config` の `ATST_ALERT_REMIND_MINUTES` で変えられます(`""` で再通知しない)。詳しくは [仕様の詳細の「毎分の監視 (check_all.sh) の動き」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#毎分の監視-check_allsh-の動き)
* 確認と復旧の手順は、同じ文面の【発生】と同じ節を見ます


#### VMインスタンスの再起動を検知したとき
```
【tradevm】サーバーの再起動を検出しました。再起動日時: 2019-04-10 03:06:38
```
* 確認と復旧の手順: [RUNBOOK の REBOOT](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-reboot)


#### モニタリングデータの書き出し停止(= EA停止)を検知したとき
```
【tradevm】【発生】land-fx のモニタリングデータが 3 分以上の間更新されていません。 EAが動いていない可能性が有ります。
【tradevm】【復帰】land-fx のモニタリングデータの更新が再開しました。
```
* 確認と復旧の手順: [RUNBOOK の MONITORING_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-monitoring)


#### 監視 EA の自動配置が効いていないとき
`~/.atst/config` で `ATST_AUTO_ATTACH_EA=1`(監視 EA の自動配置)にしているのに、起動してもモニタリングデータが出ないときに届きます。
```
【tradevm】【発生】land-fx の自動配置 (ATST_AUTO_ATTACH_EA=1) が有効ですが、起動から 3 分たってもモニタリングデータが出ていません。StartUp ini が効いていない可能性があります。確認: WINEPREFIX の drive_c/atst/startup_land_fx.ini (C:\atst\startup_land_fx.ini)、~/.atst/wine_land-fx.log、doctor.sh の auto_attach
【tradevm】【復帰】land-fx の自動配置 (ATST_AUTO_ATTACH_EA=1) でモニタリングデータが出るようになりました。
```
* 確認と復旧の手順: [RUNBOOK の MONITORING_AUTO_ATTACH_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-monitoring-auto-attach)


#### ティック(価格データ)の途絶を検知したとき
MetaTrader も監視 EA も動いているのに、ブローカーから価格が届いていないときに届きます。この間は自動売買の EA も動きません。週末は判定しません。
```
【tradevm】【発生】land-fx の価格データ（ティック）が 10 分以上更新されていません。ブローカーとの接続断・ログアウト・銘柄の配信停止の可能性があります（MetaTrader は動いていて監視データは更新されています）。この間は自動売買が動きません。
【tradevm】【復帰】land-fx の価格データ（ティック）の更新が再開しました。
```
* 確認と復旧の手順: [RUNBOOK の TICK_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-tick)


#### 取引できない状態を検知したとき
MetaTrader も監視 EA も動いているのに、自動売買の EA が注文を出せない状態が続いているときに、理由を付けて届きます。週末は判定しません。
```
【tradevm】【発生】land-fx が 5 分以上取引できない状態です: 端末の自動売買ボタンが OFF です。この間は自動売買が動きません（MetaTrader は動いていて監視データは更新されています）。
【tradevm】【復帰】land-fx が取引できる状態に戻りました。
```
* 理由は「ブローカーに接続していません」「端末の自動売買ボタンが OFF です」「口座で取引が許可されていません（閲覧専用のログインなど）」「口座で EA の取引が許可されていません」のどれかです(複数のときは並べて表示)
* 古い監視 EA(8 列の CSV)では判定しません。[監視 EA を更新する](./setup_monitoring2#監視-ea-を更新する) を参照
* 確認と復旧の手順: [RUNBOOK の TRADE_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-trade)


#### 証拠金維持率が下がったとき
建玉があって、証拠金維持率が下限(既定 200%)を下回ったときに届きます。上限(既定 300%)以上に戻ると復帰します。
```
【tradevm】【発生】land-fx の証拠金維持率が 200% を下回りました: 150.00%（建玉 2 件。MT4 は待機注文を含みます）。このまま下がるとロスカット（強制決済）になります。
【tradevm】【復帰】land-fx の証拠金維持率が 300% 以上に戻りました: 320.00%。
```
* 建玉が無くなったときも復帰します。決済かロスカットの可能性があるので、約定の通知を確認してください
* 適正な値はブローカーのレバレッジと戦略で違うので、`~/.atst/config` の `ATST_THRESHOLD_MARGIN_LOWER` / `ATST_THRESHOLD_MARGIN_UPPER` で調整してください(`ATST_THRESHOLD_MARGIN_LOWER=0` で判定しません)
* 確認と復旧の手順: [RUNBOOK の MARGIN_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-margin)


#### 建玉の添え書き
MetaTrader のプロセス停止・モニタリングデータの停止・ティック途絶・取引できない状態の【発生】【継続中】の通知には、最後の監視データに建玉があれば末尾に件数が付きます。いまの件数ではなく、その時点の監視データの件数です。
```
【tradevm】【発生】MetaTraderプロセスが動作していません: land-fx 建玉 2 件（3 分前の監視データ。MT4 は待機注文を含みます）
```


#### スプレッドの異常値を検知したとき
```
【tradevm】【発生】land-fx の5分間のスプレッド最高値が 60 以上の異常値になっています。5分間のスプレッド最高値: 73
【tradevm】【復帰】land-fx の5分間のスプレッド最高値が 30 以下の正常値に戻りました。5分間のスプレッド最高値: 20
```
* 確認と復旧の手順: [RUNBOOK の SPREAD_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-spread)


#### Ping の異常値を検知したとき
```
【tradevm】【発生】land-fx のPingが 600ms 以上の異常値になっています。現在のPing: 700ms
【tradevm】【復帰】land-fx のPingが 300ms 以下の正常値に戻りました。現在のPing: 218ms
```
* 確認と復旧の手順: [RUNBOOK の PING_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-ping)


#### 異常な値動きを検知したとき
```
【tradevm】【発生】land-fx の過去10分の値幅が 100 pips 以上の異常値になっています。高値:112.268, 安値:111.259, 10分値幅: 100.9 pips
【tradevm】【復帰】land-fx の過去10分の値幅が 50 pips 以下の正常値に戻りました。高値: 111.268, 安値: 111.26, 10分値幅: 0.8 pips
```
* 確認と復旧の手順: [RUNBOOK の PRICE_](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-price)


#### ポジションの新規／決済を検知したとき
```
【tradevm】EA16384 新規 #427844738 BUY 0.10 USDJPY, 価格 111.31 sl: 0.0000 tp: 111.36, 他: 0
【tradevm】EA16384 決済 #427844738 BUY 0.10 USDJPY 価格 111.31 → 111.32, 損益: 1.26 口座残高: 999845.77 USD, 他: 0
```
* 確認と復旧の手順: [RUNBOOK の ORDER](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-order)


#### 自己修復が動いたとき(有効にした場合だけ)
[自己修復](./setup_monitoring#自己修復任意既定-off)(既定 OFF)を有効にしている場合、MetaTrader を自動で起動・再起動したときに届きます。
```
【tradevm】【自己修復】land-fx: MT プロセス停止のため MetaTrader を起動しました (直近 24 時間で 1/3 回目)
【tradevm】【自己修復停止】land-fx: 24 時間に 3 回再起動しても直らないため、自己修復を止めています（人の確認が必要です）
```
* 確認と復旧の手順: [RUNBOOK の 自己修復](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-self-heal)


#### 日次の定時連絡
```
【tradevm】稼働OK！ 09:00:01 up 20:14,  1 user,  load average: 0.02, 0.10, 0.13
```
* LINE の今月の送信数も表示され、上限の 8 割を超えると警告が付きます([RUNBOOK の LINE_QUOTA](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-line-quota))
* 外側からの監視(ハートビート)を設定していない間は、最後に「外形監視: 未設定（推奨。setup_heartbeat.sh で設定）」の 1 行が付きます([外側からの監視(ハートビート)を設定](./setup_heartbeat))


#### 更新可能なパッケージを検知したとき
```
【tradevm】6個のアップグレード可能なパッケージが有ります。
libnss-systemd
libpam-systemd
libsystemd0
libudev1
systemd
systemd-sysv
udev
```


#### 日次の定期レポート
毎朝、MetaTrader ごとに過去 24 時間の値動き・スプレッドの文字要約が届きます。
```
【tradevm】定期レポート(過去24時間)
■land-fx (USDJPY)
スプレッド: 最小 18 / 最大 35
値動き: 安値 111.259 / 高値 112.268 (値幅 100.9 pips)
最終データ: 04/10 08:29
画像は ImgBB の API キーが未設定のため省略 (setup_imgbb.sh で設定)
```
* [ImgBB の API キーを設定](./setup_line#画像の置き場に-imgbb-を使う任意)すると、最後の行の代わりに、スプレッド推移と値動きのグラフの画像が付きます

<img src="./images/notify_spread.png" width="380px">  
<img src="./images/notify_price.png" width="380px">  

* デスクトップの画像は、口座番号・残高が写るため既定では送りません。ImgBB のキーを設定したうえで `~/.atst/config` に `ATST_IMAGE_REPORT_DESKTOP=1` を書くと付きます

<img src="./images/notify_desktop.png" width="380px">  

#### 同じ回の通知がまとまったとき
再起動後に MetaTrader が起動していなかった場合など、同じ回に複数の通知が出ると、次のように 1 通で届きます。
```
【tradevm】サーバーの再起動を検出しました。再起動日時: 2019-04-10 03:06:38

【発生】MetaTraderプロセスが動作していません: land-fx

【発生】land-fx のモニタリングデータが 3 分以上の間更新されていません。 EAが動いていない可能性が有ります。
```
* 通知は、その回のチェックを実行した順に並びます
* まとめた文が長いとき(LINE の 1 メッセージの上限は 5000 字)は、通知の区切りで分けて届きます
* 1 つのチェックが時間内に終わらず打ち切られたときは、その通知だけ回の最後に別の 1 通で届くことがあります
* 送信に失敗した通知は記録されず、次の回にまとめて送り直します

---
[Topへ戻る](./Home)
