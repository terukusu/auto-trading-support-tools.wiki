# MetaTrader をインストール・設定

## 概要
自動売買に使用する MetaTrader (以下 MT) というソフトをインストールして、自動売買に最適な設定を行います。


MetaTrader には 4 と 5 が有りますが、ここではまだ大勢を占めている MT4 をインストールします。(MT5が使いたい方は文末の「参考」をどうぞ)

※ MetaTrader4 は開発元からの配布が終わっているため、今後は急速に5へ移行が進むかもしれませんが。


## 手順

### MetaTrader をインストールする
「[VMインスタンスの GUI にリモート接続](connect_gui)」
 までが終わっている前提です。



GUIに接続するとこのような画面が表示されています。  
<img src="./images/remote9.png" width="480px">  

* この MT4 は MetaTrader の開発元が MT4 の配布を終了しているためFXブローカー(Land Prime、旧LandFX)からダウンロードしたものですが、他の任意のFXブローカーの口座を扱えるので問題ありせん


「次へ」や「完了」をクリックして進めてインストールを完了する  
<img src="./images/remote10.png" width="480px" />  

* インストールダイアログが消えたあとしばらくすると自動的にMetaTraderが立ち上がり、このような画面になります


### MetaTrader にデモ口座を設定する

デモ口座とは、リアルマネーではなく架空の資金を使ってFXのデモ取引ができる口座です。  
リアルマネー口座を使いたい場合は予めFXブローカーで開いた口座情報をここで入れることもできます。


※ デモ口座は１ヶ月程度で無効になるのでそうなった場合はメニューバーから「ファイル」→「デモ口座の申請」を選んで、あとはこのページの手順を再度実行すればOK。


「取引サーバー」ダイアログで、「新しいサーバーを追加」をクリックして、「metaq」と入力してエンター  
<img src="./images/remote11.png" width="480px" />  

* すると「MetaQuotes-Demo」というサーバーが現れるので、それを選んで「次へ」
* MetaQuotes-Demo は MetaTrader の開発元である MetaQuotes社が運営する由緒正しいデモサーバー


現れたダイアログで、「新しい *デモ* 口座」を選んで「次へ」


テキトーに入力して「次へ」  
<img src="./images/remote12.png" width="480px" />  

* 連絡が来たりするわけではないのでテキトーでOK
* 口座タイプは日本円(JPN-JPY)の方が扱いやすいかも


この画面で表示されている「ログインID」「パスワード」が新たに作成されたアカウントの情報。確認したら「次へ」  
<img src="./images/remote13.png" width="480px" />  

* 他のPCやスマホのMetaTraderからログインするには必要。このVMインスタンスでしかこのデモ口座を使わないならば忘れてOK


これでデモ口座での取引が可能になった。作成と同時にデモ口座にログインした状態になる  
<img src="./images/remote14.png" width="480px" />  
* 平日の市場が動いている時間帯ならばチカチカと値が動いている様子が確認できます


#### MetaTrader の使用メモリを削減する

格安VPSでは搭載メモリが0.5GB等、少ない場合が多いのでなるべくメモリ消費を抑えます。


取引対象の通貨ペアを仮にでも決めておかないと説明しづらいので、ここではドル円(USD/JPY)を取引対象にす。適当に自分が取引したい通貨ペアに読み替えてください。


1. チャート(グラフ)は一旦全部消す


2. 左上の「気配値表示」から取引したい通貨ペア(USDJPY)を右クリック → 「チャートに表示」を選ぶ


3. 左上の「気配値表示」内を右クリック → 「すべて非表示」を選ぶ。これで「気配値表示」が USDJPY だけになる
<img src="./images/remote15.png" width="480px" />  

    * こういう表示になるはず
    * 他の通貨はメニューバーの「表示」→「通貨ペアリスト」からいつでも追加可能


4. メニューバーの「ツール」→「オプション」で設定を開く
    * 「サーバー」タブ
        * 「ニュースを有効にする」→ チェック外す
    * 「チャート」タブ
        * 「再表示〜チャート保存」→ チェック外す
        * 下の方の「〜最大バー数」→ ２箇所とも 2000 に設定
    * 「音声」タブ
        * 「有効にする」→ チェック外す


5. メニューバーの「ファイル」→「プログラムの終了」で終了。(Mac なら Cmd+F4 でもOK。winなら Alt+F4)


6. SSHログインしているターミナルから以下を実行
```
$ ~/auto-trading-support-tools-master/minimize_mt.sh
```
```
1 MetaTraders are found.
processing: [1/1] type=MT4  path='/home/<ユーザー名>/.wine/drive_c/Program Files (x86)/<MetaTrader のフォルダ>'
delete needless files..
done
deleting needless update data.
done
```


* こういう表示になるはず(MetaTrader の数とフォルダは環境によって違います)
* これは、無駄なニュースやメッセージや値動きの履歴を削除しています


7. SSHログインしているターミナルから以下を実行して MetaTrader を起動
```
$ ~/auto-trading-support-tools-master/mtctl.sh start "Land Prime"
```
<img src="./images/remote17.png" width="480px" />  

こんなふうに余計なメッセージがスッキリ無くなっているかと思います


これで可能な限り使用メモリを削減できている状態

## 参考
### MT5 をインストールする手順

VMインスタンスへSSHログインしたターミナル上で以下を実行
```
$ wget 'https://download.mql5.com/cdn/web/metaquotes.software.corp/mt5/mt5setup.exe'
$ wine mt5setup.exe
```

* Wine 11 系ではインストーラが起動しないとの報告があります(MT4 と同じ問題)。このツールでインストールした環境なら Wine は 10 系に固定されているので問題ありません
* 2026 年 10 月の確認([#170](https://github.com/terukusu/auto-trading-support-tools/issues/170))では、winehq-stable 10 だけの環境で `mt5setup.exe /auto` のインストールが完了しませんでした。そのときは MetaQuotes の公式の Linux 向け手順(Wine staging と WebView2 を入れる)で入れられました。新しい Wine の環境では、初回に wine-mono の確認ダイアログが出て止まることがあります(キャンセルでよい)
<img src="./images/remote26.png" width="480px">  


「次へ」や「完了」をクリックして進めてインストールを完了する  
<img src="./images/remote14.png" width="480px" />  

* インストールダイアログが消えたあとしばらくすると自動的にMetaTraderが立ち上がり、このような画面になります。
MT5では自動的にデモ口座が作成されログインした状態になります。


## 次のステップ
* [LINE への通知設定(LINE 側)](create_line_token)

---
[Topへ戻る](./Home)
