# 外側からの監視の設定

## 概要
いくら VMインスタンス の内側から監視していても、
VMインスタンスそのものがダウンしたり、ネットワークがダウンした場合は LINE通知の届きようが有りません。
そのような監視は VMインスタンス の外側から行う必要が有ります。
Google Cloud Platform のモニタリングツールである Stackdriver を使用して監視を行う設定方法を紹介します。


## 準備
* Google Cloud Platform (GCP) へのの登録(無料)は完了している
    * GCP プロジェクトが作成済みでそのプロジェクトで課金が有効になっている
        * 無料枠を利用するだけでも課金の設定が必要


* [Google Compute Engine](https://console.cloud.google.com/compute/instances?authuser=1&hl=ja) のコンソールで VM インスタンスの「外部 IP」をメモておく。  
<img src="./images/remote35.png" width="380px">


## 手順
### Google App Engine (GAE) で アプリケーションを作成
GAEは全く使いませんが、この設定をしておかないと監視機能がうまく設定できないので。


1. [GAE のコンソール](https://console.cloud.google.com/projectselector2/appengine/create?hl=ja)を開く

2. 「プロジェクトの選択」からプロジェクトを選択する  
<img src="./images/remote30.png" width="380px">


3. 「アプリケーションの作成」を選択する  
<img src="./images/remote31.png" width="380px">


4. Region は「asia-northeast1」を選択する。どうせ使わないのでたとえ間違えてもOK


この時点でアプリケーションは作成されているので、
もうWebブラウザは閉じてもOK。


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

4. 「Edit in Metric Tab」をクリック  
<img src="./images/remote38.png" width="280px">

5. 赤枠の部分をこの値に変更して「Save」をクリック。が、一番上の Title の部分は何でも良い。  
<img src="./images/remote39.png" width="280px">

6. 通知先とポリシー名を設定する(赤枠の部分)  
<img src="./images/remote40.png" width="280px">

* 自分のメールアドレスを入れておくと Stackdriver の通知をメールで受け取れる
  * ドメイン指定解除をお忘れなく。 alerts@stackdriver.com から通知が届きます。  
* 「Name of Policy」は通知された時にわかりやすい名前を

7. [Google Compute Engine](https://console.cloud.google.com/compute/instances?authuser=1&hl=ja) のコンソールで VM インスタンスを「停止」してみて、しばらくしたらダウンを検知して通知が来ることを確認する


Line への通知は「Cloud Functions」と組み合わせることで簡単にできますが、それはまた別の機会に紹介します。
