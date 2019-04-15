# LINE への通知設定(LINE 側)
## 概要
auto-trading-support-tools は管理者(あなた)が LINE で通知を受け取るように作られています。  
LINE への通知には LINE Notify という機能を利用します(無料)。通知を送るためにはトークンが必要になります。
ここではトークンを取得する手順を記載しています。所要時間は３分程度です。


## 手順
### LINE にメールアドレスとパスワードを設定する
LINE Notify のWebサイトにログインするためには、LINE に設定しているメールアドレスとパスワードが必要です。


まだ設定していない場合は、[LINE Notify の 公式サイトに有るヘルプ](https://help2.line.me/line_notify/web/pc?lang=ja&contentId=20003059) の通りに設定すればOK。


### アクセストークンを発行する
1. [LINE Notify の Webサイト](https://notify-bot.line.me/ja/) を開いて、画面右上の「ログイン」からメールアドレスとパスワードでログインする


2. マイページを開く  
<img src="./images/line_notify_1.png" width="380px" />  


3. トークンを発行する  
<img src="./images/line_notify_2.png" width="280px" />  


4. トークン名はわかりやすい適当な名前、送信先は 1:1 でOK  
<img src="./images/line_notify_3.png" width="280px" />  


5. 発行したトークンは二度と表示されないのでメモ帳などにコピペしておくこと  
<img src="./images/line_notify_4.png" width="280px" />  


## 次のステップ
* [LINE への通知設定(VM 側)](setup_line)

---
[Topへ戻る](./Home)
