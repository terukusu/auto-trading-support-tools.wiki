# パケットフィルタリングの設定

## 概要
不要な通信を防ぐ設定を行います。
不要な通信とは攻撃者による悪意のある通信を含みます。


あくまで私のVPS(非GCE)ではこうしていますという例。
それぞれの環境に合わせて行わないとVMインスタンスが操作不能になったりソフトが正しく動作しなくなる危険があります。
意味がわからない場合は決して試さないでください。


## 手順
ルールを間違えると SSH でつなげなくなり、VPS 事業者のコンソールからしか戻せなくなります。そうならないよう、**5 分後に自動で全許可へ戻す保険** を仕掛けてから適用し、つながることを確かめてから保険を外します。
作業中は SSH の接続を 1 本開いたままにしておいてください。

1. 保険を仕掛ける（5 分後に全許可へ戻す）
```
$ sudo systemd-run --unit=fw-rollback --on-active=300 sh -c 'iptables -P INPUT ACCEPT; iptables -F; ip6tables -P INPUT ACCEPT; ip6tables -F'
```


2. IPv4 の不要な通信を遮断
```
$ sudo iptables-restore < ~/auto-trading-support-tools-master/templates/ip_rules_v4.txt
```


3. IPv6 の不要な通信を遮断
```
$ sudo ip6tables-restore < ~/auto-trading-support-tools-master/templates/ip_rules_v6.txt
```
* `Warning: Extension hashlimit is not supported, missing kernel module?` と表示されることがあります(OpenVZ など)。ルールは入っているので、そのまま進めて大丈夫です。


4. **別のターミナルから** 新しく SSH でつなげることを確かめる。つながったら保険を外す
```
$ sudo systemctl stop fw-rollback.timer
```
* つながらなかった場合は何もせずに 5 分待ってください。全許可に戻ります。


5. 設定を永続化。永続化するか聞かれるので「Y」と答える  
```
$ sudo apt install iptables-persistent
```  
↓既にインストール済ならこちら  
```
$ sudo netfilter-persistent save
```

### おまけ
以下のような設定もしておくといい。
* sshdの待受ポートを別ポート(例えば 10022)に変更。総当たりの攻撃やログのノイズが減ります。
    * 手順は下の「SSH のポートを変える」を参照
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


### SSH のポートを変える
例として 10022 に変えます。いきなり 22 を閉じず、**22 と 10022 の両方で待ち受ける段階を挟む** のがコツです。

1. 10022 も通すファイアウォールのルールを作る。テンプレートの 22 の行を写して 10022 の行を足す
```
$ for v in 4 6; do
    awk '/--dport 22 /{l=$0; sub(/--dport 22 /,"--dport 10022 ",l); sub(/t_sshd/,"t_sshd10022",l); print l} {print}' \
      ~/auto-trading-support-tools-master/templates/ip_rules_v$v.txt > ~/ip_rules_v$v.both.txt
    sed '/--dport 22 /d' ~/ip_rules_v$v.both.txt > ~/ip_rules_v$v.10022.txt
  done
```


2. 保険を仕掛け(上の手順 1 と同じ)、両方のポートを通すルールを適用する
```
$ sudo iptables-restore < ~/ip_rules_v4.both.txt
$ sudo ip6tables-restore < ~/ip_rules_v6.both.txt
```


3. sshd を 22 と 10022 の両方で待ち受けさせる
```
$ printf '%s\n' 'Port 22' 'Port 10022' | sudo tee /etc/ssh/sshd_config.d/05-port.conf
$ sudo sshd -t
```
* Ubuntu 22.10 以降(24.04 など)は ssh.socket で起動しているので、以下で反映します
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart ssh.socket
```
* それ以外(Debian、Ubuntu 22.04 以前など)は以下で反映します
```
$ sudo systemctl restart ssh
```


4. **手元の PC から** `ssh -p 10022 <ユーザー名>@<IPアドレス>` でつながることを確かめる。つながったら保険を外す(`sudo systemctl stop fw-rollback.timer`)
* つながらないときは、手元の PC や会社のネットワークが外向きの 10022 を止めていないかも確かめてください。外向きの通信を 80/443/22 だけに絞っている環境は珍しくありません。


5. 22 を閉じる。保険を仕掛け直してから、10022 だけのルールと設定にする
```
$ sudo iptables-restore < ~/ip_rules_v4.10022.txt
$ sudo ip6tables-restore < ~/ip_rules_v6.10022.txt
$ echo 'Port 10022' | sudo tee /etc/ssh/sshd_config.d/05-port.conf
$ sudo sshd -t
```
手順 3 と同じ方法で反映し、もう一度 10022 でつながることを確かめてから、保険を外して永続化する(`sudo netfilter-persistent save`)。


6. 手元の `~/.ssh/config` や、スマートフォンの SSH アプリの接続先のポートも 10022 に変える
```
Host tradevm
    HostName <IPアドレス>
    User <ユーザー名>
    Port 10022
```


---
[Topへ戻る](./Home)
