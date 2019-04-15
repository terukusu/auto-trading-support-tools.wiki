# 通知内容のサンプル

#### MetaTrader のクラッシュを検知したとき  
```
【tradevm】【発生】MetaTraderプロセスが動作していません: land-fx
【tradevm】【復帰】MetaTraderプロセスが再開しました: land-fx
```


#### VMインスタンスの再起動を検知したとき
```
【tradevm】サーバーの再起動を検出しました。再起動日時: 2019-04-10 03:06:38
```


#### モニタリングデータの書き出し停止(= EA停止)を検知したとき
```
【tradevm】【発生】land-fx のモニタリングデータが 3 分以上の間更新されていません。 EAが動いていない可能性が有ります。
【tradevm】【復帰】land-fx のモニタリングデータの更新が再開しました。
```


#### スプレッドの異常値を検知したとき
```
【tradevm】【発生】land-fxの５分間のスプレッド最高値が 60 以上の異常値となっています。５分間のスプレッド最高値: 73
【tradevm】【復帰】land-fxの５分間のスプレッド最高値が 30 以下の正常値に戻りました。５分間のスプレッド最高値: 20
```


#### Ping の異常値を検知したとき
```
【tradevm】【発生】land-fx のPingが 600ms 以上の異常値になっています。現在のスプレッド: 700ms
【tradevm】【復帰】land-fx のPingが 300ms 以下の正常値に戻りました。現在のPing: 218ms
```


#### 異常な値動きを検知したとき
```
【tradevm】【発生】land-fxの過去10分の値幅が 100 pips 以上の異常値になっています。高値:112.268, 安値:111.259, 10分値幅: 100.9 pips
【tradevm】【復帰】land-fxの過去10分の値幅が 50 pips 以下の正常値に戻りました。高値: 111.268, 安値: 111.26, 10分値幅: 0.8 pips
```


#### ポジションの新規／決済を検知したとき
```
【tradevm】EA16384 新規 #427844738 BUY 0.10 USDJPY, 価格 111.31 sl: 0.0000 tp: 111.36, 他: 0
【tradevm】EA16384 決済 #427844738 BUY 0.10 USDJPY 価格 111.31 → 111.32, 損益: 1.26 口座残高: 999845.77 USD, 他: 0
```


#### 日次の定時連絡
```
【tradevm】稼働OK！ 09:00:01 up 20:14,  1 user,  load average: 0.02, 0.10, 0.13
```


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


#### 日次のデスクトップ画像レポート  
```
【tradevm】デスクトップ画像(2019/04/10 10:25:56)
```
<img src="./images/notify_desktop.png" width="380px">  


#### 日次の過去24時間のスプレッドレポート  
```
【tradevm】land-fx のスプレッド推移(過去24時間)
```
<img src="./images/notify_spread.png" width="380px">  


#### 日次の過去24時間の値動きレポート  
```
【tradevm】land-fx の値動き(過去24時間)
```
<img src="./images/notify_price.png" width="380px">  

---
[Topへ戻る](./Home)
