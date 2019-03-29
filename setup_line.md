# LINE への通知設定(VM 側)

## 概要
auto-trading-support-tools は管理者(あなた)が LINE で通知を受け取る想定で作られています。  
LINE へのメッセージ送信には LINE の WebAPI へアクセスするためのトークンと、送信先であるあなたの LINEユーザーIDが必要です。
それらの情報は取得済という前提で、ここではその情報をどの様に auto-trading-support-tools に設定するのかを説明します。

## 準備
*  「[LINE への通知設定(LINE 側)](create_line_channel.md)」を参考に準備を済ませておく
   * LINE Developers でLINEボットを作成し、そのボットとフレンドになっておく
   * そのボット用の API アクセストークンを発行しておく
   * 通知先である自分のLINEユーザーIDを調べておく
       * LINE ID ではなくこういう感じの文字列 → Ucc4ba77baedb40a1603873976142c485


## 手順

VMインスタンスにSSHログインしたターミナルで以下を実行する。
```
$ ~/auto-trading-support-tools/setup_line.sh
```

↓この様に表示されるので トークンを入力してエンターキーを押下する。
```
LINE トークンを入力してください。172文字の文字列です。例：n3DganilkwSjpi....

>
```

続けて↓このようように表示されるので ユーザーID を入力してエンターキーを押下する。
```
LINE ユーザーIDを入力してください。 33文字の文字列です。例: Ucc4ba77b......

>
```

↓この様に表示されるので トークンを入力してエンターキーを押下する。
```
LINE トークンを入力してください。172文字の文字列です。例：n3DganilkwSjpi....

>
```


↓この様に聞かれるので「y」と入力してエンターキーを押下する。
```
LINE通知の設定が完了しました。テストメッセージを送信しますか？[Y/n]

>
```


ほぼリアルタイムで以下のように LINE にメッセージが届く  
<img src="./images/remote20.png" width="320px" />  


ターミナル画面は↓こうなっているはず
<img src="./images/remote28.png" width="480px" />  

## 次のステップ
* [再起動やMT4/5の監視を設定](setup_monitoring)
