# 03 仮想化

[README](../README.md) / 仮想化

## ホスト

| | pve-01 | pve-02 |
|---|---|---|
| 機種 | Beelink の小型 PC | HP EliteDesk 800 G8 |
| CPU | Intel N100(4コア) | Core i7-11700T(8コア 16スレッド) |
| RAM | 16GB | 16GB |
| ストレージ | ZFS rpool 約 470GB | ZFS rpool 約 240GB |
| NIC | Realtek(r8169) | Intel(e1000e、TSO/GSO 無効。[09](09-lessons.md)) |
| ソフトウェア | Proxmox VE 9.2、カーネル 7.0 | 同じ |
| 主な役割 | 匿名の出口、PBS、NUT サーバ、UPS の画面 | dev の CT、CI runner、外部から届く窓口、PDM |

## クラスタにしない

2台のクラスタは、片方が止まると定足数を失い、残った側でも設定変更やゲストの起動ができなくなる。避けるには QDevice のような 3票目が必要になる。前の版はクラスタと QDevice の構成だったが、v2 では 2台を独立させた。

失ったものは別の手段で補っている。

| クラスタで得られたもの | v2 での代わり |
|---|---|
| 2台を 1画面で管理 | Proxmox Datacenter Manager(PDM)で見る。操作は各ホストの画面で行う |
| VMID の重複防止 | ホストごとに VMID の範囲を分ける |
| ライブマイグレーション | なし |

### VMID の範囲

| 範囲 | 用途 |
|---|---|
| 100-199 | 基盤のゲスト(匿名の出口、UPS の画面、PDM、CI runner など) |
| 1000-1999 | pve-01 で作るゲスト |
| 2000-2999 | pve-02 で作るゲスト |

`datacenter.cfg` の `next-id` に範囲を書いてあるので、新しく作るゲストには範囲内の番号が振られる。範囲を決める前に作ったゲストには、範囲外の番号のものが残っている。

## ゲストの置き場所

```mermaid
flowchart TD
    q1{"インターネットから届く?<br/>外部のコードを動かす?"}
    q3{"匿名の出口?"}
    q2{"LAN の機器を<br/>直接見る必要がある?"}
    iso["host NAT"]
    anon["anon (VLAN 30)<br/>pve-01 のみ"]
    lan["lan (VLAN 1)<br/>基盤のみ"]
    dev["dev (VLAN 20)<br/>既定"]

    q1 -- "yes" --> iso
    q1 -- "no" --> q3
    q3 -- "yes" --> anon
    q3 -- "no" --> q2
    q2 -- "yes" --> lan
    q2 -- "no" --> dev
```

2026-11-29 時点で稼働中の 15台の内訳:

| 置き場所 | 台数 | 内容 |
|---|---|---|
| lan | 4 | PBS(VM)、UPS の画面(CT)、PDM(CT)、自作の制御系(VM。Proxmox の API を使う) |
| dev | 5 | AI エージェント、開発、記録用サービスの CT |
| anon | 1 | 匿名の出口(CT) |
| host NAT | 5 | CI runner ×2、外部から届く窓口、使い捨ての計算用 VM ×2 |

lan に置くのは例外扱いで、LAN の機器を見る必要がある基盤のゲストだけにしている。制御系の VM が lan に残っているのは既知の課題([08](08-roadmap.md))。

## mkct

dev の CT は、両ホストに置いた `mkct` で作る。

```sh
mkct myapp                          # 2 cores / 2 GiB / 16 GiB
mkct myapp --cores 4 --mem 8192 --disk 32
mkct myapp --ts                     # tailnet にも参加させる
```

- ネットワークは必ず dev(VLAN 20)、DHCP、IPv6 なし。`<名前>.dev.lan` で引ける
- 非特権 LXC、nesting=1(中で Docker も動く)、onboot=0
- テンプレートは Debian 13 を優先し、ホストが受け付けなければ Debian 12 にフォールバックする
- VMID はホストの範囲から自動で振る。名前は `a-z 0-9 -` のみで、重複は作れない
- 削除は `pct destroy --purge` だけ。ネットワーク側の後片付けはいらない

アドレスは DHCP、名前は dnsmasq、経路は subnet route、ファイアウォールは区画単位なので、CT を増やしても減らしても他の設定は変わらない。

`--ts` を付けると、CT の起動のたびにホストの hook が使い捨て(1回限り、ephemeral、10分で失効)の認証キーを発行し、CT は `tag:dev` として tailnet に参加する。停止すると logout してノードも消える。使い終わったノードが tailnet に溜まらない。ただし、これに必要な Tailscale の OAuth クライアントはまだ用意していない([08](08-roadmap.md))。

## ホストの守り

| 項目 | 内容 |
|---|---|
| 管理の入口 | 8006 と SSH の許可リスト([01](01-network.md#管理の入口)) |
| VLAN ブリッジ上のホストの IPv6 | 無効。dev や anon のゲストから link-local 経由でホストの管理画面に届かないようにする |
| ゲストのファイアウォール | pve-02 は有効で、外向きのゲストに CT ごとの規則がある。pve-01 は無効([08](08-roadmap.md)) |
| 非特権 LXC で Tailscale | `pct set <id> --dev0 /dev/net/tun` で tun を渡す |

## 更新

更新はスクリプトで次の順に行う。

1. apt と vzdump が動いていないことを確認する
2. ルートの ZFS スナップショットを取り、`/etc` を丸ごとコピーする
3. `systemd-run` で切り離して `apt full-upgrade` を実行する(SSH が切れても止まらない)
4. ログが `EXIT=0` で終わるまで再起動しない(dpkg の途中で再起動するとホストが壊れうる)
5. 再起動の時刻は選ぶ。pve-01 の再起動は匿名の出口を数分止めるので、pve-02 を先に更新し、数日あけて pve-01 を更新する
6. 最後の手段として、スナップショットでルートごと戻せる。スナップショットは timer で期限が来たら消す

## PDM

Proxmox Datacenter Manager を CT で動かし、2台を 1画面で見ている。Proxmox 側には PVEAuditor のロールだけを持つユーザーとトークンを作ったので、PDM から起動や停止はできない。操作が必要なときは、PDM の一覧から各ホストの画面に移る。PDM は pve-02 にあるので、pve-02 が止まっているときは pve-01 の画面を直接開く。
