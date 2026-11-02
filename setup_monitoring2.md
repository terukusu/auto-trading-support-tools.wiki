# ポジション新規／決済、価格、スプレッド、Pingの異常検知を設定

## 概要
[再起動やMT4/5の監視を設定](./setup_monitoring) ではVMインスタンスやMetaTraderが動き続けているかという、
どちらかというとインフラ寄りの部分の監視を設定しましたが、
ここではポジション、値動き、スプレッド、PingといったMetaTraderの内側の監視を設定します。


* ポジションの新規建て、決済の検知
* スプレッド異常の検知
* 急激な値動きの検知
* MetaTrader ⇔ ブローカー間のPing値異常の検知
* ティック(価格データ)の途絶の検知(ブローカーとの接続断・ログアウト・銘柄の配信停止など)
* 取引できない状態の検知(ブローカーとの接続断・端末の「自動売買」ボタン OFF・閲覧専用のログイン・口座の EA 取引の禁止)
* 証拠金維持率の低下の検知(建玉があるときだけ。既定は 200% 未満で発生、300% 以上で復帰。ブローカーと戦略に合わせて調整してください)


※ いまのところMT4とMT5のヘッジモードにしか対応していませんがが、近々MT5の非ヘッジモードにも対応したいと思います。

## 手順
### 監視用の EA(TerminalMonitoring)を MetaTrader のフォルダに置く
VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/setup_monitoring_ea.sh
```

※ MetaTrader を一度起動してから実行すること。MetaTrader を `Program Files` 配下にインストールした場合、EA やファイルの置き場所 (データフォルダ) は `~/.wine/drive_c/users/<ユーザー名>/AppData/Roaming/MetaQuotes/Terminal/<英数字>/` になり、これは初回起動時に作られる。`setup_monitoring_ea.sh` はこのデータフォルダを自動で探して EA を置く。どこに置いたかは `Installing TerminalMonitoring EA to ...` の行で確認できる。


### EA をチャートに載せる
EA をチャートに載せる方法は 2 つあります。どちらか一方にしてください(両方にすると、EA が 2 つ動いて同じファイルに書き出します)。

* 方法 A: 起動時に自動で載せる(`ATST_AUTO_ATTACH_EA`、試験導入)
* 方法 B: VNC で手作業で載せる(従来の方法)

#### 方法 A: 起動時に自動で載せる
`~/.atst/config` の次の 3 行を書き換えます(行が無い古い config の場合は追記します)。
```
ATST_AUTO_ATTACH_EA=1
ATST_AUTO_ATTACH_SYMBOL=USDJPY
ATST_AUTO_ATTACH_PERIOD=M5
```
* `ATST_AUTO_ATTACH_SYMBOL` は、MetaTrader の「気配値表示」にある通貨ペアの名前をそのまま書きます(ブローカーによって `USDJPYm` のように後ろに文字が付くことがあります)。売買している通貨ペアか、ティックの多い主要通貨ペアがオススメです
* `ATST_AUTO_ATTACH_PERIOD` は時間足(`M1` `M5` `M15` `M30` `H1` `H4` `D1` `W1` `MN` のどれか)。TerminalMonitoring は時間足に関係なく 15 秒ごとにデータを書き出すので何でもよい

書き換えたら、MetaTrader を止めて起動し直します(止めてよい時間に行ってください)。
```
$ ~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"
$ ~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"   ← status=stopped になるまで数秒おきに確かめる
$ ~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```
* 起動すると、指定した通貨ペア・時間足の新しいチャートが開き、TerminalMonitoring が載ります。以降は再起動時の自動起動でも同じように載ります
* ツールバーの「自動売買」(MT5 は「アルゴ取引」)は許可(緑)にしておく
* 手で `start` するときは、`ATST_TARGETS` に書いたのと同じ名前を使ってください
* 載らないときは、起動から数分で「自動配置 (ATST_AUTO_ATTACH_EA=1) が有効ですが、… モニタリングデータが出ていません」と LINE に届きます。`doctor.sh` の `auto_attach` の行で原因を確かめられます
* 仕組み・戻し方・実機での確認状況は [仕様の詳細の「監視 EA の自動配置」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#監視-ea-の自動配置-atst_auto_attach_ea試験導入) を参照

#### 方法 B: VNC で手作業で載せる
1. MetaTrader の左上の「気配値表示」から通貨ペアを右クリック→「チャート表示」を選んで、もう一つチャートを表示する。
    * EA は 1 つのチャートに 1 つしか設定できないので、売買用の EA とは別のチャートを使う
    * 時間足は何でもよい。TerminalMonitoring は時間足に関係なく 15 秒ごとにデータを書き出す
    * 通貨ペアは、売買している通貨ペアにするのがオススメ。スプレッドと値動きの監視は、このチャートの通貨ペアの価格を見ているため。ティック途絶の監視のため、ティックの少ない銘柄は避ける


2. MetaTrader の左中段の「ナビゲーター」→ 「エキスパートアドバイザ」を右クリック →「更新」を選ぶ  
<img src="./images/tm_1.png" width="640px">


3. 「エキスパートアドバイザ」の中に「TerminalMonitoring」が現れるので、右クリック→「チャートに表示」を選ぶ(見えないときはナビゲーターを下にスクロールする)  
<img src="./images/tm_2.png" width="640px">

設定ダイアログが表示されるが、今は何も設定せずに「OK」。  
<img src="./images/tm_3.png" width="640px">


4. これで「1.」で表示したチャートに TerminalMonitoring が設定され、データファイルにモニタリングデータを書き出している状態。
    * ツールバーの「自動売買」は許可(緑)のままにしておく
    * このチャートは閉じないこと。閉じると書き出しが止まり、数分後に「モニタリングデータが ... 更新されていません」と通知される
    * この設定をしていないと、LINE に「モニタリングデータがありません。TerminalMonitoring EA がチャートに設定されていない可能性が有ります。」と通知され続ける。設定すると「モニタリングデータの更新が再開しました」と届く


<img src="./images/tm_4.png" width="640px">  

* チャートの右上に「TerminalMonitoring」と笑顔のマークが出ていれば OK


### 書き出されていることを確認する
1. VMインスタンスへSSHログインしたターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/mtctl.sh monitor "Land Prime"
```


2. ↓ そうするとこのように表示されるので、しばらく眺めて15秒毎に一行ずつ増えていっていることを確認する。 確認したら Ctrl + C で終了する。
```
=================================
loading monitoring data from file: /home/<ユーザー名>/.wine/drive_c/users/<ユーザー名>/AppData/Roaming/MetaQuotes/Terminal/<ID>/MQL4/Files/terminal_monitoring.csv
press Ctrl+c to stop.
=================================
1760000000,1760007200,150.123,150.125,20,35000,0.0100,USDJPY,1,1,1,1,2,1234.56
1760000015,1760007215,150.124,150.126,20,35000,0.0100,USDJPY,1,1,1,1,2,1234.56
1760000030,1760007230,150.122,150.124,20,35000,0.0100,USDJPY,1,1,1,1,2,1234.56
1760000045,1760007245,150.123,150.125,20,35000,0.0100,USDJPY,1,1,1,1,2,1234.56
```
* 1 行は 14 列です。各列の意味は [docs/monitoring-csv.md](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/monitoring-csv.md) を参照
* 8 列で終わっている場合は古い監視 EA です。下の「監視 EA を更新する」を行ってください(古いままだと取引できない状態の検知が働きません)


3. `doctor.sh` で `ea` / `csv` の行が `OK` になっていることを確かめる。`csv` の行の末尾が `cols 14` なら新しい監視 EA です
```
$ ~/auto-trading-support-tools-master/doctor.sh
```

以降、何か異常を検知したり、ポジションの新規や決済が有れば通知されます。


↓ これらは crontab の `* * * * * check_all.sh` の 1 行がまとめて実行しています。内訳は次のとおりです
* check_order.sh ← ポジションの新規・決済(毎分 2 回)
* check_monitoring.sh ← モニタリングデータ書き出しが継続しているか
* check_ping.sh ← Ping 異常
* check_price.sh ← 値動き異常
* check_spread.sh ← スプレッド異常
* check_tick.sh ← ティック(価格データ)の途絶。`~/.atst/config` の `ATST_TICK_THRESHOLD` 秒の間、最後のティックの時刻が変わらないと通知
* check_trade_ready.sh ← 取引できない状態。`~/.atst/config` の `ATST_TRADE_READY_THRESHOLD` 秒の間ずっと、ブローカーへの接続・「自動売買」ボタン・口座の取引許可のどれかが不良だと、理由を付けて通知
* check_margin.sh ← 証拠金維持率の低下。`~/.atst/config` の `ATST_THRESHOLD_MARGIN_LOWER`(既定 200)% 未満で通知し、`ATST_THRESHOLD_MARGIN_UPPER`(既定 300)% 以上で復帰

ティック途絶と取引できない状態は、週末(UTC の金曜 20:00〜月曜 00:00)と MetaTrader の再開直後は判定しません。判定の細かい条件と設定は [仕様の詳細の「毎分の監視 (check_all.sh) の動き」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#毎分の監視-check_allsh-の動き) を参照してください。

同じ回に起きた異常・復帰の通知は 1 通にまとめて送るため、通知が数十秒ほど遅れることがあります。ポジションの新規・決済(約定)の通知はまとめず、すぐに届きます。

MetaTrader のプロセス停止・監視データの停止・ティック途絶・取引できない状態・証拠金維持率の低下が続いているときは、30 分 / 2 時間 / 12 時間後に【継続中】の再通知が届きます。通知を受けたときの確認と復旧の手順は [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md) を参照してください。

※ 以前のバージョンの crontab(`wrapper.sh "$TARGET" check_*.sh` の個別の行がある旧形式)は使わないでください。`setup_cron.sh` で新しい形式に移行できます([再起動やMT4/5の監視を設定](./setup_monitoring) を参照)。


## 監視 EA を更新する
ツールを新しい版にしたときなど、監視 EA(TerminalMonitoring)が新しくなったときは、次の手順で入れ替えます。

1. 新しい EA を MetaTrader のフォルダに置く。ツールに付いているコンパイル済みの `.ex4` / `.ex5`(と `.mq4` / `.mq5`)が、MetaTrader のフォルダの `Experts` にコピーされます
```
$ ~/auto-trading-support-tools-master/setup_monitoring_ea.sh
```
* 自分でコンパイルしたい場合は、この後に MetaTrader の MetaEditor で `TerminalMonitoring` を開いてコンパイルします(`.ex4` / `.ex5` を自分で差し替える場合も、置き場所は同じ `Experts` です)


2. MetaTrader を止めて起動し直す(止めてよい時間に。建玉があるときはスマートフォンで確認してから)
```
$ ~/auto-trading-support-tools-master/mtctl.sh stop "Land Prime"
$ ~/auto-trading-support-tools-master/mtctl.sh status "Land Prime"   ← status=stopped になるまで数秒おきに確かめる
$ ~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```
* 方法 A(自動配置)なら、起動時に新しい EA が載ります
* 方法 B(手作業)で載り直らない場合は、VNC でチャートから TerminalMonitoring を外して、もう一度「チャートに表示」で載せます
* 自己修復を有効にしている場合は、止める前に `rm ~/.atst/self_heal.enabled` で無効にしてください([再起動やMT4/5の監視を設定](./setup_monitoring) の「自己修復」)


3. `mtctl.sh monitor` で新しい行が 14 列になっていること、`doctor.sh` の `csv` の行の末尾が `cols 14` になっていることを確かめる


# 次のステップ
* [外側からの監視(ハートビート)を設定](./setup_heartbeat)

---
[Topへ戻る](./Home)
