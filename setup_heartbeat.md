# 外側からの監視(ハートビート)を設定

## 概要
VPS の内側でいくら監視していても、VPS そのものやネットワークが止まると通知の送りようが有りません。
そのような異常は VPS の外側から見張る必要が有ります。

ここでは「ハートビート」という方式を使います。

* VPS が 1 分ごとに外部の監視サービスへ「生きています」とアクセスする(`heartbeat.sh`。`check_all.sh` が毎分の監視の最後に実行する)
* アクセスが一定時間途絶えたら、監視サービスが LINE に通知する
* さらに、VPS の監視が異常(MetaTrader の停止、監視 EA の停止、ティック途絶、取引できない状態、LINE の送信失敗の連続など)を検知している間は、「生きています」の代わりに「異常です」(URL の末尾に `/fail` を付けたアクセス)を送る。監視サービスはこれもすぐに LINE に通知する

VPS の停止・ネットワークの停止に加えて、cron(定期実行)が止まった場合や、VPS からの LINE の通知が届かない状況での異常も知ることができます。通知は VPS を通らず、監視サービスから直接、いつもの LINE 公式アカウントに届きます。どの VPS でも使えます。
推奨(必須ではありません)ですが、自動売買のサーバーでは設定しておくことを強くおすすめします。

ここでは無料で使える [Healthchecks.io](https://healthchecks.io/) を例にします(無料プランで 20 個まで監視できる)。

※ 以前はこのページで Google の Stackdriver を使う方法を紹介していましたが、Stackdriver は現在の Google Cloud Monitoring に統合されて手順が変わり、LINE への通知に使っていた LINE Notify も 2025年3月に終了したため、この方式に置き換えました。


## 手順

### 監視サービスに監視を作る
1. [Healthchecks.io](https://healthchecks.io/) でアカウントを作る(メールアドレスで登録)

2. 監視(Check)を追加し、以下のように設定する
    * Period(アクセスの間隔): 1 分
    * Grace Time(遅れの許容): 3 分 以上(3 分が下限)
        * ハートビートは毎分の監視(`check_all.sh`)の最後に送るため、他のチェックに時間がかかると送信が遅れることが有ります
        * [自己修復](./setup_monitoring#自己修復任意既定-off) を有効にする場合は 5 分以上にする(再起動した回の分だけ送信の間隔が空くことがあるため)
        * 短いほど早く気づけるが、一時的なネットワークの遅れでも通知が来やすくなる

3. 表示される Ping URL(`https://hc-ping.com/` で始まる URL)をコピーする
    * この URL を知っている人は誰でも「生きている」と送れてしまうので、人に見せない

4. 通知先を LINE にする(次の「通知先を LINE にする」)

### 通知先を LINE にする
Healthchecks.io の Webhook 機能を使い、異常時に LINE Messaging API を直接呼び出します。auto-trading-support-tools の他の通知と同じ公式アカウントから届くので、通知はすべて LINE で受け取れます。

準備: 「[LINE への通知設定(LINE 側)](create_line_token)」で用意したチャネルアクセストークンとユーザー ID。

1. Healthchecks.io の「Integrations」で「Webhook」を追加する

2. 「Execute when a check goes **down**」の欄を次のように設定する
    * Method: `POST`
    * URL: `https://api.line.me/v2/bot/message/push`
    * Request Body:
    ```
    {"to":"<あなたのユーザー ID>","messages":[{"type":"text","text":"【発生】外形監視: $NAME からの生存通知が途絶えたか、監視が異常を検知しています。VPS にログインして doctor.sh を実行してください。"}]}
    ```
    * Request Headers:
    ```
    Authorization: Bearer <チャネルアクセストークン>
    Content-Type: application/json
    ```

3. 「Execute when a check goes **up**」の欄も同じ Method・URL・Headers にし、Request Body の文面だけ変える
    ```
    {"to":"<あなたのユーザー ID>","messages":[{"type":"text","text":"【復帰】外形監視: $NAME からの生存通知が正常に戻りました。"}]}
    ```

4. 保存し、監視(Check)の通知先としてこの Webhook が有効になっていることを確認する

※ `$NAME` は監視(Check)の名前に置き換わる。名前に `"` を使わないこと。
※ この方法ではチャネルアクセストークンを Healthchecks.io に預けることになる。
※ この通知も LINE の月 200 通に数えられる(停止と復帰で 2 通)。
※ Healthchecks.io に登録したメールアドレスにも、初期状態で同じ通知が届く。LINE の送信枠を使い切ったときなどの予備になるので、そのままにしておいてかまわない。

### VPS からハートビートを送る
1. VPS へ SSH ログインし、`setup_heartbeat.sh` を実行して、コピーした Ping URL を貼り付けてエンターキーを押下する
```
$ ~/auto-trading-support-tools-master/setup_heartbeat.sh
外形監視 (ハートビート) の URL を設定します。
...
> https://hc-ping.com/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx   ← 貼り付けてエンター
保存しました: ****xxxx (~/.atst/.heartbeat_url)

テストの ping を 1 回送ります。
テスト ping 成功 (HTTP 200)。外部サービスの画面で届いたことを確認してください。
```
* URL は `~/.atst/.heartbeat_url` に保存されます(本人だけが読める権限)。画面には末尾 4 文字しか出ません
* 「テスト ping 失敗」と出た場合は、URL を確かめてもう一度実行してください
* やめたい場合は、`setup_heartbeat.sh` を実行して何も入力せずにエンターキーを押下します(ファイルを消します)
* 以前の版の手順で `~/.atst/config` の `ATST_HEARTBEAT_URL=` に URL を書いた場合も、そのまま使えます(`.heartbeat_url` があればそちらが優先)


2. crontab に `check_all.sh` の行が有ることを確認する
```
$ crontab -l | grep check_all
* * * * * check_all.sh
```
* `check_all.sh` が毎分の監視の最後にハートビートを送ります。crontab に `heartbeat.sh` の行は要りません
* 以前のバージョンの crontab(`wrapper.sh` や `heartbeat.sh` の行がある旧形式)は使わないでください。`setup_cron.sh` で新しい形式に移行できます([再起動やMT4/5の監視を設定](./setup_monitoring) を参照)。旧形式の `heartbeat.sh` の行が残っていると、その行の「生きています」が「異常です」を打ち消して、監視サービスの状態が up と down を往復することがあります


3. Healthchecks.io の画面で、その監視が「up」になり、最終アクセス時刻が 1 分ごとに更新されることを確認する


4. `doctor.sh` の `heartbeat` の行が `OK` になっていることを確認する
```
$ ~/auto-trading-support-tools-master/doctor.sh
```

* 外形監視を設定していない間は、毎朝の「稼働OK」の最後に「外形監視: 未設定（推奨。setup_heartbeat.sh で設定）」の 1 行が付きます

### 「途絶えた」と「異常です」の違い
監視サービスから通知が来たら、次のどちらかです。

* **生存通知が途絶えた**: VPS の停止・ネットワークの停止・cron の停止のどれか。VPS からの LINE は届かず、EA も動いていない前提で対処します
* **「異常です」(`/fail`)が届いた**: VPS は生きていて、監視が異常を検知しています。LINE が届いていなくても、何かが起きています。`/fail` の本文には、発生中の異常の名前(`PROCESS_...` など)だけが入ります(建玉・口座などの情報は入りません)

値動き・スプレッド・Ping の異常は `/fail` になりません(LINE の通知だけです)。どの異常が `/fail` になるかの一覧は [仕様の詳細の「毎分の監視 (check_all.sh) の動き」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#毎分の監視-check_allsh-の動き) を、通知を受けたときの確認と復旧の手順は [運用手順(RUNBOOK)の HEARTBEAT の節](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#key-heartbeat) を参照してください。


### 通知のテスト(任意)
ハートビートの送信を一時的に止め、Period + Grace Time(上の設定なら 4 分程度)待つと LINE に通知が届きます。確認したら元に戻してください。元に戻ると「up」に戻った通知も届きます。

1. URL のファイルの名前を一時的に変えて、送信を止める
```
$ mv ~/.atst/.heartbeat_url ~/.atst/.heartbeat_url.off
```
* `~/.atst/config` の `ATST_HEARTBEAT_URL=` に URL を書いている場合は、その行の先頭に `#` を付けて保存します


2. 通知が届いたら、元に戻す
```
$ mv ~/.atst/.heartbeat_url.off ~/.atst/.heartbeat_url
```
* `ATST_HEARTBEAT_URL=` の場合は、付けた `#` を外して保存します
* 戻し忘れると、外側からの監視が止まったままになります。`doctor.sh` の `heartbeat` の行が `OK` に戻ったことを確かめてください


---
[Topへ戻る](./Home)
