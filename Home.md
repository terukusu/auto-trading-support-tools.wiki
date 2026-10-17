# Auto Trading Support Tools
このツール群は Linux + Wine + MetaTrader4/5 で構成する自動売買サーバーの構築と監視をサポートするツール群です。
とくに複数の MT4/5 を扱う手間を軽減するためのものです。  


このツールや関連する情報については無保証です。このツールや関連する情報を使用して被るいかなる損害も当方は一切責任を負いません。ご利用は自己責任となります。


このツール群の外側も含めた全体構成  
<img src="./images/atst_outline.png" width="640px">  


自動売買において、最も最悪の事態は「決済されないこと」です。
MetaTraderのクラッシュやサーバーの予期せぬ再起動を検知して対処をすれば被害は最小で済みます。
そのためのツール群です。


* 対応している Linux のディストリビューション
    * Ubuntu
    * Debian
    * ※ minimal版が理想。デスクトップもフォントも入っていない最低限でまっさらなのが良い


* 対象とするディストリビューション(x86_64, minimal 版)
    * Ubuntu 20.04, 22.04, 24.04
    * Debian 11, 12, 13
    * ※ サポート終了(EOL)した古い版(Ubuntu 14〜18 / Debian 8〜10 等)は切り捨て。当時は動作していたが現在は未サポート


* 現行版のインストール手順を実機で検証済みの環境
    * Ubuntu 24.04 / OpenVZ(カーネル共有型の格安VPS) / Wine 10.0 / MT4(Land Prime) — 2026年10月
    * ※ 上記以外のディストリビューションは「対象」だが現行版での実機検証はまだ。不具合があれば Issue で教えてください


* 過去の動作実績のある仮想化方式・カーネル
    * 格安VPSに多い仮想化方式 [OpenVZ](https://ja.wikipedia.org/wiki/OpenVZ) / Virtuozzo で使われるカーネル
        * 2.6.32-xxx 〜 6.x 系
    * 少しお高い VPS に多い仮想化方式 [KVM](https://ja.wikipedia.org/wiki/Kernel-based_Virtual_Machine) で使える最近のカーネル
        * 4.15.0 以降


* Wine は 10 系に固定しています
    * Wine 11 系では MT4 のインストーラが起動しないため(インストーラのデバッガ検出が誤作動する。MT5 でも同様の報告あり)。Wine 側で解決したら切り替えます
    * 詳細は [ADR 0001](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/adr/0001-wine10-pin-and-win64.md)。追跡 Issue は [#66](https://github.com/terukusu/auto-trading-support-tools/issues/66)


## このツール群でできること
* まっさらな VPS に MetaTrader4/5 (以下MT4/5) を動かすのに必要なもの一式をインストール
* VPS再起動時にMT4/5を自動起動
* 以下のことを検知してLINEに通知
    * VPSの再起動検知
    * MT4/5 のクラッシュ検知
    * ソフトウェア更新有無(自動更新はしない)
    * ポジションの変化(新規、決済)の検知
    * 価格、スプレッド、Pingの異常値検知


* [通知内容のサンプルはこちら](./notification_sample)


<img src="./images/mt4_on_linux_vps.png" width="480px"><br />
↑ こうなる。そしてこの状態を保っていることを監視するためのもの。


## このツールがインストール・設定するもの
* 既存パッケージの最新化
* 可能ならば swap 領域の作成
* vncserver + wm2
    * 要するに最小構成のGUI
* wine
    * Linux 上で Windows 用アプリを動かすソフト
* MT4 インストーラ の起動
    * MT4 のインストールは GUI での操作が必要なためインストーラ起動後は手動で進める必要あり
    * MT5を使う場合は[インストーラの起動も手動](./install_mt#mt5-%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86)
* スプレッド等のモニタリングデータをファイルに書き出すためのEA

## Google の無料VPSでの例
まっさらな Linux VPS → 自動売買開始 → 監視 → 通知 までを一通りやってみましょうヽ(=´▽`=)ﾉ


[Google Cloud Platform](https://cloud.google.com/products/?hl=ja) の一番低スペックの[VPS(VMインスタンス)](https://cloud.google.com/compute/?hl=ja)は[無料で使えて](https://cloud.google.com/free/?hl=ja)十分実用に耐えるので、とりあえずこれで。


1. [VMインスタンス作成](./create_vm_gce)
1. [自動売買に必要なものをインストール](./install_misc)
1. [VMインスタンスの GUI にリモート接続](./connect_gui)
1. [MetaTrader をインストール・設定](./install_mt)
1. [LINE への通知設定(LINE側)](./create_line_token)
1. [LINE への通知設定(VM側)](./setup_line)
1. [再起動検知やMT4/5クラッシュ検知を設定](./setup_monitoring)
1. [自動売買を開始する](./setup_ea)
1. [ポジション新規／決済、価格、スプレッド、Pingの異常検知を設定](./setup_monitoring2)


を、一通り行っている作業動画がこちら↓  
[<img src="./images/install_thumb.png" width="280px">](https://youtu.be/6kdOmCvU9ZU)

※ この動画は 2019 年に撮ったものです。Google Cloud のコンソールや MetaTrader の画面、インストールのコマンドなどが今とは違うところがあります。実際の作業は上の各ページの手順に従ってください。

### おまけ
* [外側からの監視(ハートビート)](./setup_heartbeat)
    * サーバーそのものやネットワークのダウンを検知する。VPS が毎分外部サービスへ生存を知らせ、途絶えたら外部サービスが通知する
* 不正アクセス防止のところは GCP がよしなにやってくれてるので気にしなくてOK
    * 他の格安VPSの場合はちゃんとしないと驚くほど攻撃を受けるので注意。 [設定例](./setup_iptables)
* [スマートフォンで口座を操作する](./setup_mobile_mt)
    * 緊急時の手動決済などのための備え
* [スマートフォンで自動売買サーバーを操作する](./setup_mobile_ssh)
    * これも緊急時の備え。スマートフォンからでもVMインスタンスのGUIに接続して操作できるようにしておく。
* [VPS の選び方](./best_vps)
    * メモリ・OS・仮想化方式・場所などの選ぶときの考慮事項と、年利 5% 有れば上等という投資・投機の世界でインフラ代は安ければ安いほど良いという話
* [Google 以外のVPSでの例](./setup_vps)
* [WindowsのRDPを使ってVMインスタンスの GUI にリモート接続する方法](./setup_xrdp)
* [VMにデスクトップ環境であるLXDEを導入する方法](./setup_lxde)

## 既にLinux + Wine + MetaTrader4/5 で自動売買をしている人向けの紹介

まずは crontab と、監視する MT4/5 を書く設定ファイル `~/.atst/config` です。

crontab
```
MAILTO=""
PATH="%%ATST_HOME%%:/bin:/usr/bin:/usr/local/bin" ← %%ATST_HOME%% の部分はインストール時に auto-trading-support-tools のパスに置換される

0 9 * * * check_daily.sh
* * * * * check_all.sh

@reboot    run_with_targets.sh mtctl.sh start
30 6 * * * run_with_targets.sh truncate_monitoring.sh
30 8 * * * run_with_targets.sh report_image.sh
```

`~/.atst/config` (ファイルの末尾に書きます)
```
# 監視する MetaTrader の名前 (インストール先のフォルダ名)。bash の配列で、名前ごとに ' か " で囲み、空白で区切る。
ATST_TARGETS=('Land Prime')
```

こんな感じで設定しておけば、再起動時とMT4/5プロセスが落ちたときや、ポジションの新規や決済、値動きやスプレッド、Pingに異常が有った時ににLINEへ通知してくれます。  

* `check_all.sh` は毎分の監視(再起動・約定・プロセス・監視データ・Ping・値動き・スプレッド・ハートビート)を 1 回ずつ順番に実行します。crontab の毎分の行はこの 1 行だけです。同じ回に起きた異常・復帰の通知は 1 通にまとめて LINE に送るため、通知は最大で 1 回目のチェックの実行時間分(数十秒程度)遅れることがあります。約定の通知はまとめず、すぐに届きます。
* `run_with_targets.sh` は、`@reboot` のMT4/5の自動起動、監視データの整理、画像の通知のジョブに、`ATST_TARGETS` の名前を付けて実行します。

「Land Prime」となっている部分はMT4/5がインストールされているフォルダ名なら何でもよく、複数指定可能。  指定された名前に該当するMT4/5のインストールフォルダを前方一致で検索するのでフォルダ名の先頭の一部を記載しておけばOK.

※ 指定した名前に該当する MT4/5 が見つからない場合は、監視と自動起動が効いていないことを LINE に通知します(check_process.sh)。

※ `ATST_TARGETS` が未設定・空のときや、書き間違えて読み込めなかったときは、LINE に「監視対象が設定されていません」が届きます(再起動時のMT4/5の自動起動も止まります)。`ATST_TARGETS` は必ず `~/.atst/config` の末尾に書いてください。

※ 旧形式の crontab(`TARGET="('Land Prime')"` と `wrapper.sh "$TARGET" ...` の行)も、そのまま動きます。新形式に変えるときは [README の「既存の crontab からの移行」](https://github.com/terukusu/auto-trading-support-tools#既存の-crontab-からの移行) を参照してください。


@reboot の行は再起動時のMT4/5の自動起動設定です。

mtctl.sh は 複数の MT4/5 の一覧・起動・終了・状態確認ができるスクリプトです。使い方は↓こん感じ。
```
Usage: mtctl.sh [-qsh] <list|start|status|stop|monitor> <MetaTrader Name1> [<MetaTrader Name2> ...]
	list: list MetaTrader installed
	start: start MetaTrader
	status: print status of specified MetaTrader
	stop: stop MetaTrader
	monitor: preview monitoring data file.
	<MetaTrader Name>: folder name MetaTrader installed. It's searched in a forward match. (ex: "MetaTrader 4")
	-s: when list, show running status.(slow)
	-q: quiet mode. print nothing.
	-h: help. print this message.
```
