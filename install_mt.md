# MetaTrader をインストール・設定

## 概要
自動売買に使用する MetaTrader (以下 MT) というソフトをインストールして、デモ口座を作り、自動売買に向いた設定をします。

MetaTrader には 4 と 5 が有りますが、ここではまだ大勢を占めている MT4 をインストールします。(MT5 が使いたい方は文末の「参考」をどうぞ)

※ 画面は 2026 年 11 月に、この Wiki の手順どおりに作った VM で撮ったものです(MT4 build 1492)。口座番号とパスワードは隠してあります。


## 手順

### MetaTrader をインストールする
「[VMインスタンスの GUI にリモート接続](connect_gui)」までが終わっている前提です。

GUI に接続すると、MT4 のインストーラが表示されています。「次へ」をクリックします。  
<img src="./images/mt_install_1.png" width="640px">

* この MT4 は、MetaTrader の開発元が MT4 の配布を終了しているため FX ブローカー(Land Prime)からダウンロードしたものですが、他の任意の FX ブローカーの口座を扱えるので問題ありません


インストールが進み、この画面になったら「完了」をクリックします。  
<img src="./images/mt_install_2.png" width="640px">


しばらくすると MT4 が立ち上がり、「取引サーバーを選択」の画面が出ます。  
<img src="./images/mt_install_3.png" width="640px">

* 初回の起動では、MT4 がプログラムの準備(コンパイル)をするので、画面が出るまで数分かかることがあります(e2-micro で約 2 分)


### MetaTrader にデモ口座を作る
デモ口座とは、リアルマネーではなく架空の資金を使って FX のデモ取引ができる口座です。  
リアルマネー口座を使いたい場合は、予め FX ブローカーで開いた口座の情報を「既存のアカウント」に入れます。


1. 「新しいブローカーを追加します。」の行をクリックして、`metaq` と入力してエンターキーを押下します。「MetaQuotes-Demo」が現れるので、それを選んで「次へ」  
<img src="./images/mt_demo_1.png" width="640px">

    * MetaQuotes-Demo は MetaTrader の開発元である MetaQuotes 社が運営するデモサーバーです


2. 「新しいデモ口座」が選ばれていることを確かめて「次へ」  
<img src="./images/mt_demo_2.png" width="640px">


3. お名前・E-メール・電話番号を入力し、**「貴社からのニュースレター受取りに同意します。」にチェックを入れて**「次へ」  
<img src="./images/mt_demo_3.png" width="640px">

    * 入力はテキトーで OK(連絡が来たりするわけではありません)。お名前は 5 文字以上、電話番号は 6 文字以上
    * 電話番号の左の欄(国番号)も選んでください。空のままだと「次へ」が押せません
    * ニュースレターのチェックを入れないと「次へ」が押せません
    * 口座タイプ・証拠金・レバレッジはそのままで OK


4. 表示された「ログイン ID」「パスワード」が、作られたデモ口座の情報です。確認したら「完了」  
<img src="./images/mt_demo_4.png" width="640px">

    * スマートフォンなど、他の MT からこのデモ口座にログインするときに要ります。この VM でしか使わないなら控えなくても OK


5. デモ口座にログインした状態になります。平日の市場が動いている時間帯なら、値がチカチカと動いている様子が見られます。  
<img src="./images/mt_demo_5.png" width="640px">

    * 左下の「ナビゲーター」の「口座」に、作ったデモ口座が表示されます
    * デモ口座は 1 か月程度で無効になります。そうなったらメニューバーの「ファイル」→「デモ口座の申請」から、この手順をもう一度行います


### MetaTrader の使用メモリを削減する
格安 VPS や無料枠の VM は搭載メモリが少ない(e2-micro は 1GB)ので、なるべくメモリ消費を抑えます。

取引対象の通貨ペアを仮にでも決めておかないと説明しづらいので、ここではドル円(USDJPY)を取引対象にします。自分が取引したい通貨ペアに読み替えてください。


1. チャート(グラフ)の窓を、右上の「×」で全部閉じる


2. 左上の「気配値表示」の USDJPY を右クリック →「チャート表示」を選ぶ。続けて「気配値表示」内を右クリック →「すべて非表示」を選ぶ  
<img src="./images/mt_mem_1.png" width="640px">


3. 「気配値表示」が USDJPY だけになります。チャートの窓は右上の「□」で最大化しておくと見やすいです  
<img src="./images/mt_mem_2.png" width="640px">

    * 他の通貨ペアは、メニューバーの「表示」→「通貨ペアリスト」からいつでも追加できます


4. メニューバーの「ツール」→「オプション」で設定を開き、次の 3 つのタブを変えて「OK」
    * 「サーバー」タブ: 「ニュースを有効にする」→ チェックを外す  
<img src="./images/mt_mem_3.png" width="640px">

    * 「チャート」タブ: 「再表示用に削除済チャートを保存」→ チェックを外す。下の「最大バー数」→ 2 か所とも 2000 にする  
<img src="./images/mt_mem_4.png" width="640px">

    * 「音声設定」タブ: 「有効にする」→ チェックを外す  
<img src="./images/mt_mem_5.png" width="640px">


5. メニューバーの「ファイル」→「プログラムの終了」で MT4 を終了する


6. SSH ログインしているターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/minimize_mt.sh
```
↓ こういう表示になるはず(MetaTrader の数とフォルダは環境によって違います)
```
1 MetaTraders are found.
processing: [1/1] type=MT4  path='/home/<ユーザー名>/.wine/drive_c/Program Files (x86)/Land Prime MetaTrader 4 Terminal'
delete needless files..
done
deleting needless update data.
done
```
* これは、無駄なニュースやメッセージや値動きの履歴を削除しています


7. SSH ログインしているターミナルから以下を実行して MT4 を起動する
```
$ ~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```
↓ 1 分ほどで、デモ口座にログインした状態で立ち上がります。下の「メールボックス」が空になり、余計なメッセージが無くなっています  
<img src="./images/mt_mem_6.png" width="640px">

これで可能な限り使用メモリを削減できている状態です。


### うまくいかないとき
* **MT4 の画面が固まって、クリックしても何も変わらない**: 古い版(v1.7.0 より前)の auto-trading-support-tools で入れた環境では、画面の部品(ウィンドウマネージャー wm2)が原因で MT4 が固まることがあります。「[自動売買に必要なものをインストール](install_misc)」のインストールをもう一度実行すると、軽い IceWM に切り替わって直ります(MetaTrader を止めてから実行します)。MT4 を動かしたまま直す手順は [運用手順(RUNBOOK)の「MT の固まりの切り分け」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#mt-の固まりの切り分け) にあります。
* **「次へ」が押せない**: 上の「デモ口座を作る」の 3. の、国番号とニュースレターのチェックを確かめてください


## 参考
### MT5 をインストールする手順

VM インスタンスへ SSH ログインしたターミナル上で以下を実行
```
$ wget 'https://download.mql5.com/cdn/web/metaquotes.software.corp/mt5/mt5setup.exe'
$ wine mt5setup.exe
```

* Wine 11 系ではインストーラが起動しないとの報告があります(MT4 と同じ問題)。このツールでインストールした環境なら Wine は 10 系に固定されているので問題ありません
* 2026 年 10 月の確認([#170](https://github.com/terukusu/auto-trading-support-tools/issues/170))では、winehq-stable 10 だけの環境で `mt5setup.exe /auto` のインストールが完了しませんでした。そのときは MetaQuotes の公式の Linux 向け手順(Wine staging と WebView2 を入れる)で入れられました。新しい Wine の環境では、初回に wine-mono の確認ダイアログが出て止まることがあります(キャンセルでよい)
* 「次へ」や「完了」をクリックして進めてインストールを完了すると、MT5 が立ち上がります。MT5 では自動的にデモ口座が作成され、ログインした状態になります


## 次のステップ
* [LINE への通知設定(LINE 側)](create_line_token)

---
[Topへ戻る](./Home)
