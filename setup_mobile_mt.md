# スマートフォンで口座を操作する

## 概要
監視ツールから通知を受け取った時に、システムやマーケットが異常事態に
陥っているのであれば一刻も早くポジションを決済する必要が有ります。
「いくら損するかわからない」という状態がもっとも危険だからです。


そのような時のためにここではスマートフォンから MetaTrader の口座を操作する手順を紹介します。

※ スマートフォン版 MetaTrader の画面の画像と操作の説明は 2019 年時点のものです。今のアプリとは見た目や項目名、ログインの流れが違うことがあります。「口座のログインID・パスワード・取引サーバー名でログインして、ポジション一覧から決済する」という流れは同じです。

## 手順
### MetaTrader の口座のアカウント情報を確認する
[MetaTrader にデモ口座を設定する](install_mt#metatrader-にデモ口座を設定する)の時に「ログインID」と「パスワード」をメモっていればそれでOK。忘れたならばメニューバーの「ファイル」→「デモ口座の申請」からもう一度デモ口座を作成して、「ログインID」と「パスワード」をメモしておく。  
<img src="./images/remote13.png" width="280px" />  


### スマートフォン版の MetaTrader をインストール
1. App Store や Play Store からインストールする。MetaTrader 4 と 5 は全く別物なので、PCで使っている MetaTrader に合わせる。(以下は 2019 年時点のリンクです。開けない場合はストアで「MetaTrader 4」「MetaTrader 5」を検索してください)
    * MetaTrader 4
        * [iOS版](https://itunes.apple.com/jp/app/id496212596)
        * [Android版](https://play.google.com/store/apps/details?id=net.metaquotes.metatrader4)        
    * MetaTrader 5
        * [iOS版](https://itunes.apple.com/jp/app/id413251709)
        * [Android版](https://play.google.com/store/apps/details?id=net.metaquotes.metatrader5)        

### PC版 MetaTrader の口座にログインする
1. スマートフォン版 MetaTrader を起動すると以下のような画面になるので、「既存のアカウントにログイン」を選ぶ。(2019 年時点では、何もしないと自動で新たなデモ口座が作られてしまうのですばやく行う必要があった)  
<img src="./images/mobile_mt1.jpg" width="250px" />  


2. トレードサーバーの選択。「metaq」と入れると出てくる「MetaQuotes-Demo」を選択する。  
    * これは [MetaTrader にデモ口座を設定する](install_mt#metatrader-にデモ口座を設定する) で MetaQuotes-Demo のデモ口座を作った場合です。ブローカーの口座(リアル口座など)を使っている場合は、PC版 MetaTrader でログインしている取引サーバー名(ブローカー名を含む名前)で検索して選ぶ
<img src="./images/mobile_mt2.jpg" width="250px" />  


3. トレードサーバーへログイン。「ログインID」と「パスワード」を入れて「ログイン」する。通貨ペア一覧のような画面になればログイン完了。  
<img src="./images/mobile_mt3.jpg" width="250px" />  


### ポジションをスマートフォンから決済する
※ 自動売買VMインスタンスのダウンなど、緊急で決済しなければならない場合にのみ行うこと。

赤丸のマークをタップして、未決済のポジション一覧を開く(これがその画面)。決済したいポジションを長押しして、「決済」→ 次の画面でもういちど「決済」  
<img src="./images/mobile_mt4.jpg" width="250px" />  


### 通知を受けたときの使い方
異常の通知を受けたら、VPS の MetaTrader を止めたり再起動したりする前に、まずこのアプリで建玉・口座残高・接続状態を確かめます。建玉はブローカー側にあり、VPS の MetaTrader を止めても消えませんが、EA の決済は VPS の MetaTrader が動いている間しか働きません。

確認の順番は [運用手順(RUNBOOK)の「最初の 3 手」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#最初の-3-手) を、SSH での確認は [スマートフォンでVMインスタンスへSSH接続](./setup_mobile_ssh) を参照してください。


---
[Topへ戻る](./Home)
