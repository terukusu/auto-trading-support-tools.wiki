# 外側からの監視の設定(ハートビート)

## 概要
VPS の内側でいくら監視していても、VPS そのものやネットワークが止まると通知の送りようが有りません。
そのような異常は VPS の外側から見張る必要が有ります。

ここでは「ハートビート」という方式を使います。

* VPS が 1 分ごとに外部の監視サービスへ「生きています」とアクセスする(`heartbeat.sh`。`check_all.sh` が毎分の監視の最後に実行する)
* アクセスが一定時間途絶えたら、監視サービスがメールなどで通知する

VPS の停止・ネットワークの停止に加えて、cron(定期実行)が止まった場合も検知できます。どの VPS でも使えます。

ここでは無料で使える [Healthchecks.io](https://healthchecks.io/) を例にします(無料プランで 20 個まで監視できる)。

※ 以前はこのページで Google の Stackdriver を使う方法を紹介していましたが、Stackdriver は現在の Google Cloud Monitoring に統合されて手順が変わり、LINE への通知に使っていた LINE Notify も 2025年3月に終了したため、この方式に置き換えました。


## 手順

### 監視サービスに監視を作る
1. [Healthchecks.io](https://healthchecks.io/) でアカウントを作る(メールアドレスで登録)

2. 監視(Check)を追加し、以下のように設定する
    * Period(アクセスの間隔): 1 分
    * Grace Time(遅れの許容): 3 分 以上(3 分が下限)
        * ハートビートは毎分の監視(`check_all.sh`)の最後に送るため、他のチェックに時間がかかると送信が遅れることが有ります
        * 短いほど早く気づけるが、一時的なネットワークの遅れでも通知が来やすくなる

3. 表示される Ping URL(`https://hc-ping.com/` で始まる URL)をコピーする
    * この URL を知っている人は誰でも「生きている」と送れてしまうので、人に見せない

4. 通知先を確認する。初期状態で登録したメールアドレスに通知が届く
    * 他の通知と同じく LINE で受け取りたい場合は、下の「LINE で通知を受け取る」を設定する

### VPS からハートビートを送る
1. VPS へ SSH ログインし、`~/.atst/config` を開いて `ATST_HEARTBEAT_URL=` の行にコピーした URL を書く(行が無ければ追加する)
```
ATST_HEARTBEAT_URL=https://hc-ping.com/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

2. 手動で一度実行して、エラーが出ないことを確認する
```
$ ~/auto-trading-support-tools-master/heartbeat.sh
```

3. crontab に `check_all.sh` の行が有ることを確認する
```
$ crontab -l | grep check_all
* * * * * check_all.sh
```
* 新しい形式では `heartbeat.sh` の行は無く、`check_all.sh` が毎分の監視の最後にハートビートを送ります
* 以前のバージョンで cron を設定した場合(`heartbeat.sh` の行がある)は、その行のままで動きます。`heartbeat.sh` の行が無い場合は `crontab -e` で `check_reboot.sh` の行の下に `* * * * * heartbeat.sh` を追加してください
* 新しい形式へ移行する場合は [README の「既存の crontab からの移行」](https://github.com/terukusu/auto-trading-support-tools#既存の-crontab-からの移行) を参照してください

4. Healthchecks.io の画面で、その監視が「up」になり、最終アクセス時刻が 1 分ごとに更新されることを確認する


### LINE で通知を受け取る(推奨)
Healthchecks.io の Webhook 機能を使い、異常時に LINE Messaging API を直接呼び出します。auto-trading-support-tools の他の通知と同じ公式アカウントから届きます。

準備: 「[LINE への通知設定(LINE 側)](create_line_token)」で用意したチャネルアクセストークンとユーザー ID。

1. Healthchecks.io の「Integrations」で「Webhook」を追加する

2. 「Execute when a check goes **down**」の欄を次のように設定する
    * Method: `POST`
    * URL: `https://api.line.me/v2/bot/message/push`
    * Request Body:
    ```
    {"to":"<あなたのユーザー ID>","messages":[{"type":"text","text":"【発生】外形監視: $NAME からの生存通知が途絶えました。VPS かネットワークが止まっている可能性が有ります。"}]}
    ```
    * Request Headers:
    ```
    Authorization: Bearer <チャネルアクセストークン>
    Content-Type: application/json
    ```

3. 「Execute when a check goes **up**」の欄も同じ Method・URL・Headers にし、Request Body の文面だけ変える
    ```
    {"to":"<あなたのユーザー ID>","messages":[{"type":"text","text":"【復帰】外形監視: $NAME からの生存通知が再開しました。"}]}
    ```

4. 保存し、監視(Check)の通知先としてこの Webhook が有効になっていることを確認する

※ `$NAME` は監視(Check)の名前に置き換わる。名前に `"` を使わないこと。
※ この方法ではチャネルアクセストークンを Healthchecks.io に預けることになる。
※ この通知も LINE の月 200 通に数えられる(停止と復帰で 2 通)。

### 通知のテスト(任意)
ハートビートの送信を一時的に止め、Period + Grace Time(上の設定なら 4 分程度)待つとメール(LINE を設定した場合は LINE にも)が届きます。確認したら元に戻してください。元に戻ると「up」に戻った通知も届きます。

* 新しい形式(`check_all.sh`)の場合: `~/.atst/config` の `ATST_HEARTBEAT_URL=` の行の先頭に `#` を付けて保存します(送信が止まります)。確認したら `#` を外して元に戻してください。
    * `crontab -e` で `check_all.sh` の行をコメントアウトする方法でも止められますが、他の毎分の監視も止まるので、短時間で必ず元に戻してください。
* 旧形式(`heartbeat.sh` の行がある)の場合: `crontab -e` で `heartbeat.sh` の行の先頭に `#` を付けて保存し、確認したら `#` を外して元に戻してください。


---
[Topへ戻る](./Home)
