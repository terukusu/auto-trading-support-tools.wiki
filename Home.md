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
    * ティック(価格データ)の途絶の検知(ブローカーとの接続断・ログアウト・銘柄の配信停止など)
    * 取引できない状態の検知(ブローカーとの接続断・端末の自動売買ボタン OFF・閲覧専用のログイン・口座の EA 取引の禁止)
    * 証拠金維持率の低下の検知(建玉があるときだけ。既定は 200% 未満で発生、300% 以上で復帰。ブローカーと戦略に合わせて調整してください)
    * 異常が続いているときは、30 分 / 2 時間 / 12 時間後に再通知
* 外部の監視サービスを使った、VPS の外側からの監視(ハートビート)
* 設定や監視の状態の自己診断(`doctor.sh`)
* MetaTrader が落ちた・固まったときの自動の起動・再起動(自己修復。既定 OFF)


* [通知内容のサンプルはこちら](./notification_sample)
* 通知を受けたときの確認と復旧の手順は [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md)


<img src="./images/mt4_on_linux_vps.png" width="480px"><br />
↑ こうなる。そしてこの状態を保っていることを監視するためのもの。


## このツールがインストール・設定するもの
* 既存パッケージの最新化
* 可能ならば swap 領域の作成
* vncserver + wm2
    * 要するに最小構成のGUI
    * VNC のパスワードはインストール時に乱数で作り、最後の結果表示に 1 回だけ出します
* wine
    * Linux 上で Windows 用アプリを動かすソフト
    * 新規導入のときだけ、任意で Wine の `Z:` ドライブを外せます(`ATST_INSTALL_NO_ZDRIVE=1`。[自動売買に必要なものをインストール](./install_misc) を参照)
* MT4 インストーラ の起動
    * MT4 のインストールは GUI での操作が必要なためインストーラ起動後は手動で進める必要あり
    * MT5を使う場合は[インストーラの起動も手動](./install_mt#mt5-%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86)
* スプレッド等のモニタリングデータをファイルに書き出すためのEA
    * チャートへの配置は、VNC での手作業か、起動時の自動配置(`ATST_AUTO_ATTACH_EA=1`)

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
1. [外側からの監視(ハートビート)を設定](./setup_heartbeat)
    * 推奨(必須ではありません)。VPS・ネットワーク・cron の停止と、監視が異常を検知している状態(LINE が届かないときも)を、LINE とは別の経路(外部サービスのメールなど)で知らせます


を、一通り行っている作業動画がこちら↓  
[<img src="./images/install_thumb.png" width="280px">](https://youtu.be/6kdOmCvU9ZU)

※ この動画は 2019 年に撮ったものです。Google Cloud のコンソールや MetaTrader の画面、インストールのコマンドなどが今とは違うところがあります。実際の作業は上の各ページの手順に従ってください。

### 困ったとき
* まず `doctor.sh` で診断します(読み取り専用で、何も変更しません)。見る項目は [README の「自己診断 (doctor.sh)」](https://github.com/terukusu/auto-trading-support-tools#自己診断-doctorsh)
* LINE に異常の通知が届いたときの確認と復旧の手順は、通知の種類ごとに [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md) にまとめてあります。まずは [最初の 3 手](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#最初の-3-手) から
* その他は [Tips](./tips)

### 導入スクリプトの配布について
* 「[自動売買に必要なものをインストール](./install_misc)」で実行する `init_atst.sh` は、リリース版(git tag)の zip をダウンロードし、埋め込まれた sha256 と一致したときだけ展開してインストールを始めます。gist の URL は今までと同じです
* 詳しくは [README の「導入スクリプトの配布について」](https://github.com/terukusu/auto-trading-support-tools#導入スクリプトの配布について)

### おまけ
* 不正アクセス防止のところは GCP がよしなにやってくれてるので気にしなくてOK
    * 他の格安VPSの場合はちゃんとしないと驚くほど攻撃を受けるので注意。 [設定例](./setup_iptables)
* [スマートフォンで口座を操作する](./setup_mobile_mt)
    * 緊急時の手動決済などのための備え
* [スマートフォンで自動売買サーバーを操作する](./setup_mobile_ssh)
    * これも緊急時の備え。スマートフォンからでもVMインスタンスのGUIに接続して操作できるようにしておく。
    * 見るだけなら VNC を開かずに SSH で `doctor.sh` / `snap.sh` を使う
* [VPS の選び方](./best_vps)
    * メモリ・OS・仮想化方式・場所などの選ぶときの考慮事項と、年利 5% 有れば上等という投資・投機の世界でインフラ代は安ければ安いほど良いという話
* [Google 以外のVPSでの例](./setup_vps)
* [WindowsのRDPを使ってVMインスタンスの GUI にリモート接続する方法](./setup_xrdp)
* [VMにデスクトップ環境であるLXDEを導入する方法](./setup_lxde)

## 既にLinux + Wine + MetaTrader4/5 で自動売買をしている人向けの紹介

まずは crontab と、監視する MT4/5 を書く設定ファイル `~/.atst/config` です。設定が合っているか確かめたいときは、`doctor.sh` で診断できます([README の「自己診断 (doctor.sh)」](https://github.com/terukusu/auto-trading-support-tools#自己診断-doctorsh))。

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

`~/.atst/config` (ファイルの末尾に書きます。書き方は [README の「~/.atst/config の書き方」](https://github.com/terukusu/auto-trading-support-tools#atstconfig-の書き方))
```
# 監視する MetaTrader の名前 (インストール先のフォルダ名)。bash の配列で、名前ごとに ' か " で囲み、空白で区切る。
ATST_TARGETS=('Land Prime')
```

こんな感じで設定しておけば、再起動時とMT4/5プロセスが落ちたときや、ポジションの新規や決済、値動きやスプレッド、Pingに異常が有った時や、ティックが途絶えた時、取引できない状態が続いた時、証拠金維持率が下がった時にLINEへ通知してくれます。  

* `check_all.sh` は毎分の監視(再起動・約定・プロセス・監視データ・ティック・取引可否・証拠金維持率・Ping・値動き・スプレッド・ハートビート)を 1 回ずつ順番に実行します。crontab の毎分の行はこの 1 行だけです。同じ回に起きた異常・復帰の通知は 1 通にまとめて LINE に送るため、通知は最大で 1 回目のチェックの実行時間分(数十秒程度)遅れることがあります。約定の通知はまとめず、すぐに届きます。動きの詳細(継続中の再通知、ハートビートの `/fail`、ログの場所など)は [README の「毎分の監視 (check_all.sh) の動き」](https://github.com/terukusu/auto-trading-support-tools#毎分の監視-check_allsh-の動き) を参照してください。
* `run_with_targets.sh` は、`@reboot` のMT4/5の自動起動、監視データの整理、定期レポート(値動き・スプレッドの要約と画像)のジョブに、`ATST_TARGETS` の名前を付けて実行します。
* 監視 EA のチャートへの配置は、`~/.atst/config` の `ATST_AUTO_ATTACH_EA=1` で起動時に自動にできます([README の「監視 EA の自動配置」](https://github.com/terukusu/auto-trading-support-tools#監視-ea-の自動配置-atst_auto_attach_ea試験導入))。
* MetaTrader が落ちた・固まったときに自動で起動・再起動する自己修復は、既定 OFF です([README の「自己修復 (opt-in、既定 OFF)」](https://github.com/terukusu/auto-trading-support-tools#自己修復-opt-in既定-off))。

「Land Prime」となっている部分はMT4/5がインストールされているフォルダ名なら何でもよく、複数指定可能。  指定された名前に該当するMT4/5のインストールフォルダを前方一致で検索するのでフォルダ名の先頭の一部を記載しておけばOK.

※ 指定した名前に該当する MT4/5 が見つからない場合は、監視と自動起動が効いていないことを LINE に通知します(check_process.sh)。

※ `ATST_TARGETS` が未設定・空のときや、書き間違えて読み込めなかったときは、LINE に「監視対象が設定されていません」が届きます(再起動時のMT4/5の自動起動も止まります)。`ATST_TARGETS` は必ず `~/.atst/config` の末尾に書いてください。

※ 旧形式の crontab(`TARGET="('Land Prime')"` と `wrapper.sh "$TARGET" ...` の行)は使わないでください。旧形式の行がある場合は `setup_cron.sh` で新しい形式に移行できます([README の「既存の crontab からの移行」](https://github.com/terukusu/auto-trading-support-tools#既存の-crontab-からの移行))。


@reboot の行は再起動時のMT4/5の自動起動設定です。

mtctl.sh は 複数の MT4/5 の一覧・起動・終了・状態確認ができるスクリプトです。使い方は↓こん感じ。
```
Usage: mtctl.sh [-qsh] <list|start|restart|status|stop|monitor> <MetaTrader Name1> [<MetaTrader Name2> ...]
	list: list MetaTrader installed
	start: start MetaTrader (waits first for the X display, up to ATST_X_WAIT seconds, default 120, 0: no wait)
	restart: stop (TERM, up to 15 s; then KILL, up to 5 s) and start MetaTrader. exit 1: could not stop, 2: busy
	status: print status of specified MetaTrader
	stop: stop MetaTrader
	monitor: preview monitoring data file.
	<MetaTrader Name>: folder name MetaTrader installed. It's searched in a forward match. (ex: "MetaTrader 4")
	-s: when list, show running status.(slow)
	-q: quiet mode. print nothing.
	-h: help. print this message.
```

`start` / `restart` の細かい動き(X の起動待ち、二重起動を防ぐロックなど)は [README](https://github.com/terukusu/auto-trading-support-tools#既にlinux--wine--metatrader45-で自動売買をしている人向けの紹介) の mtctl.sh の説明を参照してください。
