# パケットフィルタリングの設定

## 概要
不要な通信を防ぐ設定を行います。
不要な通信とは攻撃者による悪意のある通信を含みます。


あくまで私のVPS(非GCE)ではこうしていますという例。
それぞれの環境に合わせて行わないとVMインスタンスが操作不能になったりソフトが正しく動作しなくなる危険があります。
意味がわからない場合は決して試さないでください。


## 手順
1. IPv4 の不要な通信を遮断
```
$ sudo iptables-restore < ~/auto-trading-support-tools-master/templates/ip_rules_v4.txt
```


2. IPv6 の不要な通信を遮断
```
$ sudo ip6tables-restore < ~/auto-trading-support-tools-master/templates/ip_rules_v6.txt
```


3. 設定を永続化。永続化するか聞かれるので「Y」と答える  
```
$ sudo apt install iptables-persistent
```  
↓既にインストール済ならこちら  
```
$ sudo dpkg-reconfigure iptables-persistent
```

### おまけ
以下のような設定もしておくといい。
* sshdの待受ポートを別ポート(例えば 10022)に変更。
    * iptablesで許可するポートも合わせて変更が必要
* SSHは公開鍵認証のみ許可(パスワード認証は拒否)
* root での SSH ログインを禁止し、X11 転送を切り、認証を試せる回数を減らす。  
  `/etc/ssh/sshd_config.d/10-hardening.conf` を作って以下を書く。
```
PermitRootLogin no
X11Forwarding no
MaxAuthTries 3
```
  設定を確かめてから反映する。反映しても、いまつないでいる SSH は切れない。念のため、別のターミナルで新しく SSH でつなげることを確かめてから、元の接続を閉じる。
```
$ sudo sshd -t
$ sudo systemctl reload ssh
```
* 使っていないサービスを止める。例えば avahi-daemon（mDNS）は、自動売買サーバーには要らない。  
  外から届く状態で待ち受けているものは `sudo ss -tulpn` で確かめられる。
```
$ sudo systemctl disable --now avahi-daemon.socket avahi-daemon.service
$ sudo systemctl mask avahi-daemon.socket avahi-daemon.service
```


---
[Topへ戻る](./Home)
