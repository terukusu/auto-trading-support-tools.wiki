# スマートフォンで口座をを操作する

## 概要
監視ツールから通知を受け取った時に、システムやマーケットが異常事態に
陥っているのであれば一刻も早くポジションを決済する必要が有ります。
「いくら損するかわからない」という状態がもっとも危険だからです。


そのような時のためにここではスマートフォンから MetaTrader の口座を操作する手順を紹介します。

## 手順
### MetaTrader の口座のアカウント情報を確認する
[MetaTrader にデモ口座を設定する](install_mt#metatrader-にデモ口座を設定する)の時に「ログインID」と「パスワード」をメモっていればそれでOK。忘れたならばメニューバーの「ファイル」→「デモ口座の申請」からもう一度デモ口座を作成して、「ログインID」と「パスワード」をメモしておく。  
<img src="./images/remote13.png" width="280px" />  


### スマートフォン版の MetaTrader をインストール
1. App Store や Play Store からインストールする。MetaTrader 4 と 5 は全く別物なので、PCで使っている MetaTrader に合わせる。
    * MetaTrader 4
        * [iOS版](https://itunes.apple.com/jp/app/id496212596)
        * [Android版](https://play.google.com/store/apps/details?id=net.metaquotes.metatrader4)        
    * MetaTrader 5
        * [iOS版](https://itunes.apple.com/jp/app/id413251709)
        * [Android版](https://play.google.com/store/apps/details?id=net.metaquotes.metatrader5)        

### PC版 MetaTrader の口座にログインする
1. スマートフォン版 MetaTrader を起動すると以下のような画面になるので、「既存のアカウントにログイン」を選ぶ。何もしないと自動で新たなデモ口座が作られてしまうのですばやく行うこと。  
<img src="./images/mobile_mt1.jpg" width="250px" />  


2. トレードサーバーの選択。「metaq」と入れると出てくる「MetaQUotes-Demo」を選択する。  
<img src="./images/mobile_mt2.jpg" width="250px" />  


3. トレードサーバーへログイン。「ログインID」と「パスワード」を入れて「ログイン」する。通貨ペア一覧のような画面になればログイン完了。  
<img src="./images/mobile_mt3.jpg" width="250px" />  


### ポジションをスマートフォンから決済する
※ 自動売買VMインスタンスのダウンなど、緊急で決済しなければならない場合にのみ行うこと。

赤丸のマークをタップして、未決済のポジション一覧を開く(これがその画面)。決済したいポジションを長押しして、「決済」→ 次の画面でもういちど「決済」  
<img src="./images/mobile_mt4.jpg" width="250px" />  


---
[Topへ戻る](./Home)
