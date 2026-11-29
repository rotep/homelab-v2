<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" width="96" height="96" alt="homelab-v2">
</picture>

### homelab-v2

_Proxmox VE 2台と VLAN、Tailscale で組んだ自宅のインフラ_

[![Proxmox VE](https://img.shields.io/badge/proxmox_ve-9.2-E57000?style=flat-square&logo=proxmox&logoColor=white)](https://www.proxmox.com/)
[![PBS](https://img.shields.io/badge/proxmox_backup_server-enabled-E57000?style=flat-square&logo=proxmox&logoColor=white)](https://www.proxmox.com/en/products/proxmox-backup-server/overview)
[![OpenWrt](https://img.shields.io/badge/openwrt-gl_4.9.1-00B5E2?style=flat-square&logo=openwrt&logoColor=white)](https://openwrt.org/)
[![Tailscale](https://img.shields.io/badge/tailscale-grants_%2B_acl_tests-242424?style=flat-square&logo=tailscale&logoColor=white)](https://tailscale.com/)
[![WireGuard](https://img.shields.io/badge/wireguard-mullvad-88171A?style=flat-square&logo=wireguard&logoColor=white)](https://www.wireguard.com/)

</div>

---

## 概要

自宅のインフラの設計を記録したリポジトリ。Proxmox VE 2台の上で 15台のゲスト(CT 11・VM 4)を動かしている。

ネットワークは信頼の度合いで 4つに分けている。家の LAN、AI エージェントと開発用の dev、匿名の出口だけを置く anon、外部のコードを動かすものを閉じ込めるホスト内の NAT。管理の入口は Tailscale のタグと grants で絞り、外部からの入口は Cloudflare Tunnel だけにしている。

設計の判断には、その理由と、あきらめたことを併記した。分かっている弱点は [docs/08-roadmap.md](docs/08-roadmap.md) にまとめている。

---

## ネットワーク

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" alt="network topology">
</picture>

| 区画 | VLAN | 出口 | 置いているもの |
|---|---|---|---|
| lan | 1 | WAN | 管理用 PC、Proxmox ホスト、PBS、家族の機器 |
| dev | 20 | WAN | AI エージェントと開発用の CT。lan へは届かない |
| anon | 30 | Mullvad のみ | Tailscale の exit node 1台。トンネルが落ちると通信は止まる |
| host NAT | - | ホストで NAT | CI runner、外部から届く窓口。private 宛ては全部捨てる |

zone のファイアウォールはルーター(GL-MT6000)に集めた。規則が 1か所で読める代わりに、ルーターは単一障害点になる。家庭の規模ではこれで十分と判断している。

IPv4 は MAP-E の共有アドレスで、同じ宛先へ同時に張れる接続は家全体で 240本まで。見回りではこの値を宛先ごとに数えている。

外部からの入口は Cloudflare Tunnel の 2本だけで、ルーターの port forward は 0件。UPnP も動かしていない(2026-11-29 に確認)。

詳細: [docs/01-network.md](docs/01-network.md)

---

## VPN

Tailscale は管理と外出先からの接続に使う。ルーターが subnet router として lan と dev の経路を広告し、anon は広告しない。

タグの方針は単純で、人の端末はタグなし(`autogroup:member`)、機械はすべて役割のタグにする。タグ付きのノードは人の権限から外れるので、AI エージェントの CT が乗っ取られても Proxmox には届かない。ポリシーには `tests` を書き、エージェントやルーターから管理系のポートに届かないことを、保存のたびに検査させている。

- `tag:pve`: Proxmox 2台
- `tag:owner-phone`: 持ち主のスマホ。Proxmox には 22 と 8006 だけ
- `tag:agent`: AI エージェントの CT。エージェント同士の 22 と、PC 上の 1サービスだけ
- `tag:dev`: dev の CT。`tag:dev` 同士だけ
- `tag:router`, `tag:exit-anon`: 送り元としての grant を持たない

持ち歩く端末の通信は、自宅の exit node から Mullvad に出している。Tailscale の Mullvad アドオンは使っていない。アドオンだと、誰がどのサーバを使ったかが Tailscale 側に残るためだ。Mullvad のサーバは 4台を登録しておき、WireGuard の handshake が止まったら自動で次のサーバに切り替える。

詳細: [docs/02-vpn.md](docs/02-vpn.md)

---

## 仮想化

Proxmox はクラスタにしていない。2台のクラスタは片方が止まると定足数を失い、残った側も操作できなくなる。前の版ではクラスタに QDevice を足していたが、v2 で 2台を独立させた。

- [Proxmox VE](https://www.proxmox.com/): 2台とも 9.2、ストレージは ZFS
- Proxmox Datacenter Manager: 2台を 1画面で見る。API トークンは PVEAuditor のみ
- [Proxmox Backup Server](https://www.proxmox.com/en/products/proxmox-backup-server/overview): 毎日のバックアップ先。VM として pve-01 上で動く
- `mkct`: dev の CT を作る自作のスクリプト。VLAN、DHCP、名前の登録まで済ませる。VMID はホストごとに範囲を分けている
- [NUT](https://networkupstools.org/): UPS の状態を 2台に配る

詳細: [docs/03-virtualization.md](docs/03-virtualization.md)

---

## バックアップと電源

PBS へのバックアップは毎日取る。PBS が守る相手と同じ pve-01 上にあるため、PBS のデータ用ディスクを ZFS の差分で毎日取り出し、暗号化して別の機械の USB ディスクに置いている。この複製から戻せることは、2026-11-06 に実際に戻して確かめた。家の外には置いていない。

UPS(OMRON BN150R)は常に `OL BYPASS` を返す。NUT 2.8 はこの状態で通信が切れると UPS 故障とみなし、即座にホストを止めてしまう。そこで NUT は監視だけに使い、停止の判断は upssched のタイマーに任せている。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/power-sequence-dark.svg">
  <img src="assets/power-sequence-light.svg" alt="ups shutdown sequence">
</picture>

詳細: [docs/04-backup.md](docs/04-backup.md), [docs/05-power-and-resilience.md](docs/05-power-and-resilience.md)

---

## ハードウェア

| 機器 | 台数 | CPU | RAM | ディスク | OS | 用途 |
|---|---|---|---|---|---|---|
| GL.iNet GL-MT6000 | 1 | - | - | - | GL 4.9.1 (OpenWrt 21.02) | ルーター、zone FW、WireGuard |
| D-Link DGS-1100-08P | 1 | - | - | - | - | L2 スイッチ、802.1Q |
| Beelink mini PC | 1 | Intel N100 | 16GB | ZFS 約 470GB | Proxmox VE 9.2 | pve-01: 匿名の出口、PBS、NUT サーバ |
| HP EliteDesk 800 G8 | 1 | Core i7-11700T | 16GB | ZFS 約 240GB | Proxmox VE 9.2 | pve-02: dev の CT、CI runner、PDM |
| デスクトップ PC | 1 | Core Ultra 9 285K | - | - | Windows 11 + WSL2 | 管理用、バックアップの複製先 |
| dynaEdge DE100 | 2 | Core m7 | 8GB | 128GB SSD | Ubuntu Server 24.04 | LLM エージェントの実験用(tailnet 外) |
| OMRON BN150R | 1 | - | - | - | - | UPS |
| TP-Link Tapo C200 | 1 | - | - | - | - | ネットワークカメラ |

---

## クラウドへの依存

| サービス | 用途 |
|---|---|
| [Tailscale](https://tailscale.com/) | 管理用の VPN、ACL、SSH |
| [Mullvad](https://mullvad.net/) | 匿名の出口。アカウント番号だけで契約 |
| [Cloudflare](https://www.cloudflare.com/) | Tunnel。外部からの唯一の入口 |
| [ntfy](https://ntfy.sh) | 見回り、フェイルオーバー、バックアップ失敗のプッシュ通知 |
| [GitHub](https://github.com/) | このリポジトリと、self-hosted runner の接続先 |

---

## ドキュメント

```sh
docs
├── 01-network.md               # 区画、ファイアウォール、管理の入口
├── 02-vpn.md                   # Tailscale のタグと ACL、匿名の出口
├── 03-virtualization.md        # クラスタにしない理由、ゲストの置き場所、mkct
├── 04-backup.md                # PBS、暗号化した複製、リストア
├── 05-power-and-resilience.md  # UPS と NUT、単一障害点
├── 06-monitoring.md            # 見回りと通知
├── 07-devices.md               # 機器ごとの設定
├── 08-roadmap.md               # 既知の課題
└── 09-lessons.md               # 障害から決めた運用ルール
```

IP アドレス、tailnet 名、機器の識別子は載せていない。アドレスは `<lan>/24` のような役割の名前で書いている。
