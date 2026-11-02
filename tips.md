# Tips

* [スマホで自動売買サーバーを操作する](./setup_mobile_ssh)
    * 見るだけなら VNC を開かずに `doctor.sh` / `snap.sh` で(「見るだけなら VNC を開かない」の節)
* [スマホで口座を操作する](./setup_mobile_mt)
* [VPS の選び方](./best_vps)
* [GCP **以外** の格安VPSでの例](./setup_vps)
* [不正アクセス対策](./setup_iptables)
* [外側からの監視(ハートビート)](./setup_heartbeat)

## 困ったとき
* 設定や監視の状態の診断: `~/auto-trading-support-tools-master/doctor.sh`(読み取り専用。[仕様の詳細の「自己診断 (doctor.sh)」](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/REFERENCE.md#自己診断-doctorsh))
* 通知を受けたときの確認と復旧: [運用手順(RUNBOOK)](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md)
    * [最初の 3 手](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#最初の-3-手)
    * [MT の固まりの切り分け](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#mt-の固まりの切り分け)(VNC でクリックが効かない、モニタリングデータが止まった)
    * [VNC の既知の罠](https://github.com/terukusu/auto-trading-support-tools/blob/master/docs/RUNBOOK.md#vnc-の既知の罠)(「記事」タブを開かない、クリック位置のずれ、パスワードを忘れたとき)
* 通知の文面の例: [通知内容のサンプル](./notification_sample)

---
[Topへ戻る](./Home)
