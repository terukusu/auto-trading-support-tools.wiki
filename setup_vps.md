# 一般的なVPSで自動売買環境を構築

## 概要
Google Compute Engine **ではない** 一般的なVPSでの自動売買環境構築手順を紹介します。

## 手順

### VPSサービスでVPSを購入
VPSが使用可能になると以下の情報が提供される。メールで案内が届くことが多い。

* IPアドレス
    * 外部IP, External IP という、外から(貴方のPCから)アクセスするためのIPアドレス
* SSH接続ポート(特に情報がない場合は気にしなくてOK. 標準の22のはず)
* rootユーザー(管理者)パスワード
    * 登録時に自分で指定する場合も、VPSサービス側で発行する場合も有る

オススメは [mrVM](https://mrvm.net/) というサービスの「[VPS - NAT256 (SG-Singapore)](https://clients.mrvm.net/cart.php?a=confproduct&i=1)」。おすすめポイントは「[オススメVPS](./best_vps)」のコーナーに記載の通り。

mrVM を使うなら登録時のOperatingSystem(OS)選択は「Debian8」を選ぶこと。（一度使用可能になった後、管理サイトからOS再インストールするときは Ubuntu16 も選べるのでそれでも良い)

### 初期設定
1. まずはrootユーザーでVPSにアクセス
```
$ ssh root@<IPアドレス>
or
$ ssh -P <ポート> root@<IPアドレス>
```


```
$ apt install -y sudo
```
