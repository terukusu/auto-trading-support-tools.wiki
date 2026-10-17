# LINE への通知設定(VM 側)

## 概要
auto-trading-support-tools は管理者(あなた)が LINE で通知を受け取るように作られています。
ここでは「[LINE への通知設定(LINE 側)](create_line_token)」で用意したチャネルアクセストークンとユーザー ID を auto-trading-support-tools に設定します。

## 準備
* 「[LINE への通知設定(LINE 側)](create_line_token)」の手順で、チャネルアクセストークン(長期)とあなたのユーザー ID を用意し、公式アカウントを友だちに追加しておく


## 手順

VMインスタンスにSSHログインしたターミナルで以下を実行する。
```
$ ~/auto-trading-support-tools-master/setup_line.sh
```

↓この様に表示されるので、チャネルアクセストークンを貼り付けてエンターキーを押下する。
```
LINE Messaging API のチャネルアクセストークン(長期)を入力してください。
(LINE Notify のトークンは使えません。手順は Wiki の「LINE への通知設定(LINE 側)」を参照)
```

↓続けてユーザー ID を貼り付けてエンターキーを押下する。
```
LINE の送信先 ID (あなたのユーザー ID。U で始まる文字列。グループに送る場合はグループ ID) を入力してください。
```

↓この様に聞かれるので「y」と入力してエンターキーを押下する。
```
LINE通知の設定が完了しました。テストメッセージを送信しますか？[Y/n]
```

ほぼリアルタイムで、公式アカウントから「【サーバー名】Hello!」というメッセージが LINE に届く。

「失敗しました」と表示された場合は、トークンとユーザー ID の貼り間違い、公式アカウントを友だちに追加していないこと、を確認して設定をやり直す。失敗の詳細は `~/.atst/line_error.log` に記録されている。

入力した値は `~/.atst/.line_token` と `~/.atst/.line_id` に保存される(本人だけが読める権限)。

## 画像の置き場に ImgBB を使う(任意・おすすめ)
毎朝の画像のレポートは、何も設定しなければ無料の匿名の置き場(Litterbox、Uguu)を使います。これらは不調なことがあるので、無料の [ImgBB](https://imgbb.com/) の API キーを設定しておくと安定します。

1. https://imgbb.com/signup で無料のアカウントを作ってログインする
2. https://api.imgbb.com/ を開き、「Get API key」を押してキーをコピーする
3. VMインスタンスで以下を実行し、キーを貼り付けてエンターキーを押下する
```
$ ~/auto-trading-support-tools-master/setup_imgbb.sh
```
「成功しました」と表示されれば完了。キーは `~/.atst/.imgbb_key` に保存される(本人だけが読める権限)。

* 画像は既定で 7 日で消える。変えたい場合は `~/.atst/config` の `ATST_IMGBB_EXPIRATION` を秒で指定する(60〜15552000)
* ImgBB に失敗したときは、自動で Litterbox、Uguu の順に試す
* ImgBB の利用規約は個人・非商用の利用が前提
* やめたい場合は、`setup_imgbb.sh` を実行して何も入力せずにエンターキーを押下する

## 次のステップ
* [再起動やMT4/5の監視を設定](setup_monitoring)

---
[Topへ戻る](./Home)
