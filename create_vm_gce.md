# VMインスタンス作成

## 概要
対象の Ubuntu / Debian が動く VPS ならばなんでもOK(対象の版は [Topページ](./Home) を参照)。  
ですがここでは例として、試しやすい Google Cloud Platform (GCP) に Ubuntu 24.04 Minimal の VM インスタンスを、無料枠の条件に収まる設定で作成します。


## 前提
* Google Cloud Platform (GCP) へのの登録(無料)は完了している
    * GCP プロジェクトが作成済みでそのプロジェクトで課金が有効になっている
        * 無料枠を利用するだけでも課金の設定が必要
* 無料枠の条件を確認している。条件は Google 側で変わることがあるので、最新の [Google Cloud の無料枠(Compute Engine)](https://cloud.google.com/free/docs/free-cloud-features#compute) を確認すること
    * 2026 年 10 月時点の条件: マシンタイプ `e2-micro` を 1 台、リージョンは `us-west1` / `us-central1` / `us-east1` のどれか、標準永続ディスク(`pd-standard`)30GB まで
    * 条件から外れる設定(マシンタイプやリージョンを変える、ディスクを増やすなど)にすると課金される
* [gcloud コマンド](https://cloud.google.com/sdk/downloads?hl=JA)がインストール済み
* gcloud コマンドが認証済で、使用するGCPプロジェクトがデフォルトプロジェクトになっている


## VM 作成

ローカルマシンのターミナルで以下を実行
```
$ gcloud compute instances create tradevm --machine-type e2-micro --zone us-west1-b --image-project ubuntu-os-cloud --image-family ubuntu-minimal-2404-lts-amd64 --boot-disk-type pd-standard --boot-disk-size 30
.....

NAME     ZONE        MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP     STATUS
tradevm  us-west1-b  e2-micro                   xx.xxx.x.x   xxx.xxx.xxx.xxx  RUNNING
```  

ディスク容量が少なすぎてパフォーマンスが・・・のようなエラーメッセージが出るが気にせず進めてOK

* `e2-micro` のメモリは 1GB と少なめ。次のステップのインストールのスクリプトが 1GB の swap を作る(2026 年 10 月に e2-micro で確認)。MetaTrader を複数動かすなら、より大きいマシンを検討する(無料枠からは外れる)
* 使っているイメージが配られているかは以下で確かめられる(`READY` と出ればOK)
```
$ gcloud compute images describe-from-family ubuntu-minimal-2404-lts-amd64 --project ubuntu-os-cloud --format='value(name,status)'
```


VMインスタンスへSSHログイン

```
$ gcloud compute ssh <任意のユーザー名>@tradevm
```

* 任意のユーザー名のところは英数字で。今後も同じものを使うのであまり投げやりな名前にしないように  
* 初回の場合はここでSSHの暗号化鍵の生成が行われるが、よしなに肯定的に進めればOK


## 次のステップ
* [自動売買に必要なものをインストール](install_misc)

---
[Topへ戻る](./Home)
