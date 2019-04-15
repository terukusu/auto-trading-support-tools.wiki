# LINE への通知設定(VM 側)

## 概要
auto-trading-support-tools は管理者(あなた)が LINE で通知を受け取るように作られています。  
LINE への通知には LINE Notify という機能を利用します(無料)。通知を送るためにはトークンが必要になります。
ここでは取得したトークンをどの様に auto-trading-support-tools に設定するのかを説明します。

## 準備
*  「[LINE への通知設定(LINE 側)](create_line_token)」を参考にトークンを発行しておく


## 手順

VMインスタンスにSSHログインしたターミナルで以下を実行する。
```
$ ~/auto-trading-support-tools-master/setup_line.sh
```

↓この様に表示されるので トークンを入力してエンターキーを押下する。
```
LINE トークンを入力してください。43文字の文字列です。例：n3DganilkwSjpi....

>
```


↓この様に聞かれるので「y」と入力してエンターキーを押下する。
```
LINE通知の設定が完了しました。テストメッセージを送信しますか？[Y/n]

>
```


ほぼリアルタイムで以下のように LINE にメッセージが届く  
<img src="./images/line_notify_5.png" width="280px" />  


ターミナル画面は↓こうなっているはず
<img src="./images/line_notify_6.png" width="480px" />  

## 次のステップ
* [再起動やMT4/5の監視を設定](setup_monitoring)

---
[Topへ戻る](./Home)
