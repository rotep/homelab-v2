# 01 ネットワーク

[README](../README.md) / ネットワーク

## 回線

IPv4 は MAP-E(IPv4 over IPv6)で、他の契約者と共有する 1つのアドレスから出る。MAP-E では使えるポートが限られ、同じ宛先への同時接続は家全体で 240本が上限になる。この上限が設計にいくつか影響している。

- ルーターの見回りでは、接続の総数ではなく、宛先ごとの同時接続数の最大値を数える。200 を超えたら警告する。
- Mullvad への WireGuard は IPv4 の UDP 1本で張る。上限への影響はほぼない。
- dev の CT の利用規則に「大量の並列接続を避ける」と書いている。

IPv6 は lan にだけ /64 を配る。dev と anon は IPv4 のみ。anon で IPv6 が使えると、Mullvad を経由せずに外へ出る経路ができてしまうので、そもそもアドレスを持たせていない。

## 物理配線

```mermaid
flowchart LR
    onu["ONU"] -- "WAN" --> router["GL-MT6000"]
    router -- "trunk: 1U 20T 30T" --> sw["DGS-1100-08P"]
    router -. "Wi-Fi: VLAN 1" .- wifi["スマホ、DE100、家の機器"]
    sw -- "1U" --> pc["管理用 PC"]
    sw -- "1U 20T 30T" --> pve1["pve-01"]
    sw -- "1U 20T" --> pve2["pve-02"]
```

VLAN 30 は pve-01 のポートにしか流していない。匿名の出口は pve-01 にあり、他の機器は配線の時点で VLAN 30 に入れない。スイッチには STP がないので、Loopback Detection を有効にしている。

## 区画

| 区画 | アドレス | 出口 | 用途 |
|---|---|---|---|
| lan (VLAN 1) | `<lan>/24` | WAN | 管理用 PC、Proxmox ホスト、家族の機器、LAN を見る必要がある基盤の CT |
| dev (VLAN 20) | `<dev>/24` | WAN | AI エージェントと開発用の CT |
| anon (VLAN 30) | `<anon>/24` | Mullvad のみ | 匿名の出口の CT 1台 |
| VLAN 10 | - | - | 予約。ルーターの IoT 用テンプレートとアドレスが重なるため使っていない |
| host NAT | ホスト内の `/24` ×2種類 | ホストで NAT | CI runner、外部から届く窓口、使い捨ての VM |

dev の CT は DHCP でアドレスを受け取り、ルーターの dnsmasq に `<host>.dev.lan` として登録される。tailnet 側からも Split DNS で同じ名前を引ける。CT を作っても消しても、他の設定は変えなくてよい。

## ファイアウォール

ルーターの zone 間の通信(行が送り元、列が宛先)。

| | lan | dev | anon | WAN | Mullvad | ルーター本体 |
|---|---|---|---|---|---|---|
| lan | - | 許可 | 拒否 (注1) | 許可 | - | 許可 |
| dev | 拒否 | 許可 | 拒否 | 許可 | - | DHCP, DNS, ping |
| anon | 拒否 | 拒否 | - | 拒否 | 許可 | DHCP, ping (注2) |
| tailnet | 許可 | 許可 | 経路なし | - | - | ACL による |

- 注1: 例外として、exit node の Tailscale の UDP ポート 1つだけを lan から開けている。これがないと、家の中の端末も中継サーバ経由になって遅い。戻りは conntrack で通るので、anon から lan への新規接続は拒否のまま。
- 注2: anon には DHCP で Mullvad の DNS を配る。ルーターの DNS を使うと、名前解決が自宅の回線から出てしまう。

### host NAT

Proxmox ホストの中だけにあるブリッジで、VLAN ではない。ゲストの通信はホストで NAT されてから LAN に出る。ホストの iptables で、private 宛て(10/8, 172.16/12, 192.168/16, CGNAT, link-local)と、ホストへの新規接続を捨てる。pve-02 ではさらに、ゲストごとに Proxmox のファイアウォールで出口を絞っている。CI runner が外へ出られるのは、決まった 2つの公開リゾルバへの DNS と 80/443 だけ。外部から届く窓口の CT は、受信を一切受け付けない。

CI runner と窓口を dev に置かない理由: dev は自分のコードとエージェントのための区画で、dev の中同士は通信できる。runner は外部のリポジトリのコードを実行し、窓口はインターネットから届く。どちらかが乗っ取られたときに dev の他の CT へ広がらないよう、どこにも届かない場所に隔離した。

### トレードオフ

zone のファイアウォールをルーターに集めたので、規則は 1か所で読めるが、ルーターが単一障害点になる。dev の中の横移動は止めていない。IoT 用の区画はまだなく、カメラやプリンタは lan にいる([08](08-roadmap.md))。

## 管理の入口

```mermaid
flowchart LR
    pc["管理用 PC"]
    member["持ち主の端末<br/>autogroup:member"]
    phone["持ち主のスマホ<br/>tag:owner-phone"]
    agent["AI エージェント<br/>tag:agent, tag:dev"]
    subgraph pve["Proxmox ホスト"]
        ui["8006 Web UI / API"]
        ssh["22 SSH"]
    end
    pdm["PDM<br/>read only"]

    pc -- "LAN、許可リスト" --> ui
    member -- "Tailscale SSH" --> ssh
    phone -- "22, 8006 のみ" --> pve
    pc --> pdm
    pdm -- "PVEAuditor のトークン" --> ui
    agent -. "ACL で拒否" .-> pve
```

| 対象 | 絞り方 |
|---|---|
| Proxmox 8006 | pveproxy の許可リスト。localhost、管理用 PC、API を使う基盤のゲスト 2台、tailnet の範囲だけ |
| Proxmox SSH | 普段は Tailscale SSH(ACL と SSH ポリシーで制御)。sshd 側でも、root は鍵のみ、LAN からの root は管理用 PC のみ、管理用 PC・tailnet・localhost 以外は全ユーザー拒否 |
| Tailscale | 人の端末とスマホだけが Proxmox に届く。エージェントのタグからは届かない([02](02-vpn.md)) |
| PDM | 2台を見るだけ。PDM の CT 自体も、受信を管理用 PC とルーター(tailnet 経由の持ち主の端末)に限定 |
| ルーター | SSH は鍵のみ。dev と anon からルーター本体へは DHCP、DNS、ping だけ |
| インターネット | port forward なし。入口は Cloudflare Tunnel の 2本(Webhook を CT に届けるもの、窓口の CT が中から張るもの)。2026-11-29 に、redirect 0件、UPnP デーモンなし、WAN からの受信は DHCP と ICMPv6 などの標準規則のみ、WAN から LAN への IPsec 規則は無効、を確認 |

8006 と SSH の許可リストは、30日分の pveproxy と sshd のログから実際の送り元を拾って作った。

## 変更の手順

ルーターと Proxmox の管理の入口は、設定を誤ると自分が締め出される。変更は次の手順で行う。

1. 変更をスクリプトにしてリポジトリに置く
2. 変更前に `/etc/<file>.bak-<日付>` を作る
3. `apply` で適用する。300秒以内に `confirm` しなければ自動で元に戻る
4. 確認して、時刻付きで記録する

ルーターには `nohup` も `setsid` もないので、SSH が切れても止まらないよう `start-stop-daemon -b` で切り離して実行する。

## SQM

lan 側に cake を入れている。帯域は回線の実効値より少し低く設定した。Shortcut-FE(カーネルの通常の転送経路を迂回するソフトウェアの高速化)は止めている。動かしたままだとパケットが qdisc を通らず、cake が効かない。転送を CPU で処理するぶん、ルーターの CPU に負荷がかかる。flow offloading は MAP-E と相性の悪い例があるため、最初から使っていない。
