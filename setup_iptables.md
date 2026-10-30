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

1. ルールのファイルを作る。テンプレート(`templates/ip_rules_v4.txt` / `ip_rules_v6.txt`)は SSH のポートが `%%SSH_PORT%%` になっていて、そのままでは使えません。`setup_iptables.sh` で今の SSH のポートに置き換えたものをファイルに保存します
```
$ sudo sshd -T | grep -i '^port '      ← 今の SSH のポートを確かめる(例: port 22)
$ ~/auto-trading-support-tools-master/setup_iptables.sh --port 22 > ~/rules.v4
$ ~/auto-trading-support-tools-master/setup_iptables.sh --port 22 --v6 > ~/rules.v6
```
* `setup_iptables.sh` はルールを表示するだけで、適用はしません
* `[warn] nothing is listening on TCP port ...` と出た場合は、ポートが合っていません。そのまま適用すると締め出されます
* HTTP/HTTPS(80/443)の行はコメントアウトしてあります。公開サイトを同居させるときだけ、`~/rules.v4` / `~/rules.v6` の該当行の先頭の `#` を外します


2. ルールを試す(適用はしない)
```
$ sudo iptables-restore --test < ~/rules.v4
$ sudo ip6tables-restore --test < ~/rules.v6
```
* エラーで失敗した場合は、適用しないでください。SSH と ICMP の行は hashlimit という機能を使うので、対応していないカーネルではここで失敗します


3. 保険を仕掛ける（5 分後に全許可へ戻す）
```
$ sudo systemd-run --unit=fw-rollback --on-active=300 sh -c 'iptables -P INPUT ACCEPT; iptables -F; ip6tables -P INPUT ACCEPT; ip6tables -F'
```


4. IPv4 と IPv6 の不要な通信を遮断(今の SSH の接続は開いたままにしておく)
```
$ sudo iptables-restore < ~/rules.v4
$ sudo ip6tables-restore < ~/rules.v6
```


5. **別のターミナルから** 新しく SSH でつなげることを確かめる。つながったら保険を外す
```
$ sudo systemctl stop fw-rollback.timer
```
* つながらなかった場合は何もせずに 5 分待ってください。全許可に戻ります。


6. 設定を永続化。永続化するか聞かれるので「Y」と答える  
```
$ sudo apt-get update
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

1. 10022 も通すファイアウォールのルールを作る。22 のルールに 10022 の行を足したもの(both)と、10022 だけのもの(10022)を作る
```
$ A=~/auto-trading-support-tools-master
$ $A/setup_iptables.sh --port 10022 > ~/ip_rules_v4.10022.txt
$ $A/setup_iptables.sh --port 10022 --v6 > ~/ip_rules_v6.10022.txt
$ for v in 4 6; do
    awk '/--dport 22 /{l=$0; sub(/--dport 22 /,"--dport 10022 ",l); sub(/t_sshd/,"t_sshd10022",l); print l} {print}' \
      <($A/setup_iptables.sh --port 22 $([ $v = 6 ] && echo --v6)) > ~/ip_rules_v$v.both.txt
  done
```
* 10022 ではまだ何も待ち受けていないので、`[warn] nothing is listening on TCP port 10022` と出ます。この段階では問題ありません
* 適用する前に、どのファイルも `sudo iptables-restore --test < <ファイル>`(v6 は `ip6tables-restore`)で確かめます


2. 保険を仕掛け(上の手順 3 と同じ)、両方のポートを通すルールを適用する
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
