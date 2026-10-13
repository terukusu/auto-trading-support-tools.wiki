> **このページの手順は使えません。** Stackdriver は Google Cloud Monitoring に統合されて画面と手順が変わり、LINE への通知に使っていた LINE Notify も 2025年3月に終了しました。外側からの監視は「[外側からの監視の設定(ハートビート)](./setup_heartbeat)」を参照してください。以下は記録として残しています。

# 外側からの監視の設定

## 概要
いくら VMインスタンス の内側から監視していても、
VMインスタンスそのものがダウンしたり、ネットワークがダウンした場合は 通知の届きようが有りません。
そのような監視は VMインスタンス の外側から行う必要が有ります。


Google Cloud Platform のモニタリングツールである Stackdriver を使用して監視を行い、問題を検知すればメールで通知する設定方法を紹介します。


問題が発生して1〜2分以内に検知されます。


また、メールより少し複雑ですが、LINE Notify へ通知することも可能です。
LINEへ通知したい方は[こちら](../../stackdriver-line-notify)を御覧ください。


## 準備
* Google Cloud Platform (GCP) へのの登録(無料)は完了している
    * GCP プロジェクトが作成済みでそのプロジェクトで課金が有効になっている
        * 無料枠を利用するだけでも課金の設定が必要


* [Google Compute Engine](https://console.cloud.google.com/compute/instances?authuser=1&hl=ja) のコンソールで VM インスタンスの「外部 IP」をメモておく。  
<img src="./images/remote35.png" width="380px">


## 手順

### Stackdriver でワークスペースを作成
1. [Stackdriver](https://app.google.stackdriver.com/accounts/create) へ Webブラウザでアクセス


2. プロジェクトを選択して「Create Workspace」をクリック  
<img src="./images/remote32.png" width="380px">


3. Add Goog 云々と言われるが気にせず「Continue」


4. Monitor AWS 云々と言われるが気にせず「Skip AWS Setup」


5. Install the 云々と言われるが気にせず「Continue」


6. Get Reports 云々と言われるが「No reports」を選んで「Continue」


7. 最後に「Launch Monitoring」  
<img src="./images/remote33.png" width="280px">


### Stackdriver で監視を設定

1. 「Monitor Uptime」の「CREATE CHECK」をクリック  
<img src="./images/remote34.png" width="180px">


2. 「Hostname」には「準備」で調べた VMインスタンスの「外部 IP」を入れる。Titleは適当に。他は一言一句このまま入れる。最後に「Test」ボタンをクリックして「SUCCESS」と表示されれば設定は正しいので「Save」で保存  
<img src="./images/remote36.png" width="380px">


3. 「Create Alerting Policy」をクリック  
<img src="./images/remote37.png" width="280px">


4. title を入れて「Save」をクリック  
<img src="./images/remote41.png" width="280px">


5. 通知先を入力して「Add Notification Channel」、ポリシー名も設定して、  「Save」で保存
<img src="./images/remote40.png" width="280px">


* 自分のメールアドレスを入れておくと Stackdriver の通知をメールで受け取れる
  * ドメイン指定解除をお忘れなく。 alerts@stackdriver.com から通知が届きます。  
* 「Name of Policy」は通知された時にわかりやすい名前を


7. [Google Compute Engine のコンソールで](https://console.cloud.google.com/compute/instances?authuser=1&hl=ja) VM インスタンスを「停止」してみて、しばらくしたらダウンを検知して通知が来ることを確認する  
<img src="./images/remote42.png" width="280px">  

設定直後は最初はデータが溜まるのに時間がかかるので、検知に20分ほどかかることがあります。


8. ダウンが検知された VM インスタンスに対して、[Google Compute Engine のコンソールで](https://console.cloud.google.com/compute/instances?authuser=1&hl=ja) VM インスタンスを「開始」してみて、しばらくしたら回復を検知して通知が来ることを確認する  
<img src="./images/remote43.png" width="280px">


---
[Topへ戻る](./Home)
