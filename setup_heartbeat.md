# 外側からの監視の設定(ハートビート)

## 概要
VPS の内側でいくら監視していても、VPS そのものやネットワークが止まると通知の送りようが有りません。
そのような異常は VPS の外側から見張る必要が有ります。

ここでは「ハートビート」という方式を使います。

* VPS が 1 分ごとに外部の監視サービスへ「生きています」とアクセスする(`heartbeat.sh`)
* アクセスが一定時間途絶えたら、監視サービスがメールなどで通知する

VPS の停止・ネットワークの停止に加えて、cron(定期実行)が止まった場合も検知できます。どの VPS でも使えます。

ここでは無料で使える [Healthchecks.io](https://healthchecks.io/) を例にします(無料プランで 20 個まで監視できる)。

※ 以前はこのページで Google の Stackdriver を使う方法を紹介していましたが、Stackdriver は現在の Google Cloud Monitoring に統合されて手順が変わり、LINE への通知に使っていた LINE Notify も 2025年3月に終了したため、この方式に置き換えました。


## 手順

### 監視サービスに監視を作る
1. [Healthchecks.io](https://healthchecks.io/) でアカウントを作る(メールアドレスで登録)

2. 監視(Check)を追加し、以下のように設定する
    * Period(アクセスの間隔): 1 分
    * Grace Time(遅れの許容): 3 分 程度
        * 短いほど早く気づけるが、一時的なネットワークの遅れでも通知が来やすくなる

3. 表示される Ping URL(`https://hc-ping.com/` で始まる URL)をコピーする
    * この URL を知っている人は誰でも「生きている」と送れてしまうので、人に見せない

4. 通知先を確認する。初期状態で登録したメールアドレスに通知が届く
    * 「Integrations」から他の通知先(スマートフォンのアプリなど)も追加できる

### VPS からハートビートを送る
1. VPS へ SSH ログインし、`~/.atst/config` を開いて `ATST_HEARTBEAT_URL=` の行にコピーした URL を書く(行が無ければ追加する)
```
ATST_HEARTBEAT_URL=https://hc-ping.com/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

2. 手動で一度実行して、エラーが出ないことを確認する
```
$ ~/auto-trading-support-tools-master/heartbeat.sh
```

3. crontab に `heartbeat.sh` の行が有ることを確認する
```
$ crontab -l | grep heartbeat
* * * * * heartbeat.sh
```
* 無い場合(以前のバージョンで cron を設定した場合)は `crontab -e` で `check_reboot.sh` の行の下に `* * * * * heartbeat.sh` を追加する

4. Healthchecks.io の画面で、その監視が「up」になり、最終アクセス時刻が 1 分ごとに更新されることを確認する


### 通知のテスト(任意)
`crontab -e` で `heartbeat.sh` の行の先頭に `#` を付けて保存し、Period + Grace Time(上の設定なら 4 分程度)待つとメールが届きます。確認したら `#` を外して元に戻してください。元に戻ると「up」に戻った通知も届きます。


---
[Topへ戻る](./Home)
