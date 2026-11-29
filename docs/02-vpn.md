# 02 VPN

[README](../README.md) / VPN

Tailscale は管理と外出先からの接続に、Mullvad(WireGuard)は持ち歩く端末の匿名の出口に使っている。

## Tailscale

| 項目 | 設定 | 理由 |
|---|---|---|
| subnet router | ルーターが lan と dev の経路を広告。anon は広告しない | 家の機器に Tailscale を入れなくても外から届く。anon は tailnet から見えなくする |
| LAN 内のノード | ルーター、管理用 PC、Proxmox は `accept-routes=false` | 有効にすると自分の LAN への経路が tailscale0 に吸われ、LAN 直の SSH が切れる([09](09-lessons.md)) |
| ルーターの設定の巻き戻り | GL のファームウェアはインターフェースが上がるたびに Tailscale の設定を戻す。hotplug スクリプトで 25秒後にかけ直す | GL の管理画面から Tailscale を触らないことと組み合わせている |
| DNS | MagicDNS を有効化。`dev.lan` は Split DNS でルーターに問い合わせる | dev の CT を tailnet の内外で同じ名前で引ける |
| タグ付きノードの鍵 | ほとんど期限なし(2台だけ期限あり) | サーバの鍵切れによる停止を避ける。その分 ACL で到達先を狭くしている |

## タグと grants

人の端末はタグなし(`autogroup:member`)、それ以外はすべて役割のタグを付ける。タグ付きのノードは人の権限から外れる。

以下は 2026-11-20 に管理画面から書き出したポリシーの要約。正本は管理画面で、2026-11-29 時点の照合はしていない([08](08-roadmap.md))。

| タグ | 対象 | 送り元として届く先 |
|---|---|---|
| (autogroup:member) | 持ち主の PC、ノート PC、タブレット | ほぼ全部。exit node を使える |
| `tag:pve` | Proxmox 2台 | ほぼ全部(ホスト間の操作用) |
| `tag:owner-phone` | 持ち主のスマホ | 人の端末、dev、2つの subnet。Proxmox は 22 と 8006、エージェントの Web は 443 のみ |
| `tag:router` | ルーター | なし |
| `tag:exit-anon` | 匿名の出口の CT | なし |
| `tag:dev` | tailnet に参加する dev の CT | `tag:dev` 同士のみ |
| `tag:agent` | AI エージェントの CT | `tag:agent` 同士の 22、PC 上の 1サービスのポートのみ |
| 外部エージェント用のタグ | 家の外で動く AI エージェントの環境 | WSL の 22、DE100 2台の 22 のみ |
| 制御系のタグ(数種類) | 自作の制御系 | 受け側のみ。人の端末、Proxmox、スマホから 443 |
| `tag:key2` | 自作 OS を試す実験端末 | exit node 経由のインターネット、人の端末と Proxmox の 22、KDE Connect のポートのみ |

### 送り元の権限を持たないタグ

`tag:router` と `tag:exit-anon` には、送り元としての grant を書いていない。exit node はインターネットの通信を中継するので、乗っ取られても tailnet のどこにも届かないようにしてある。ルーターには、subnet route を通って tailnet に出てくる家の機器もぶら下がる。ルーターをタグ付きにして権限をなくせば、そうした機器も tailnet には届かない。

### エージェントのタグを分けた経緯

以前は AI エージェントの CT もタグなしで、人の端末と同じ扱いだった。人の端末は SSH ポリシーで Proxmox に root で入れる(確認なし)ので、エージェントの CT が乗っ取られると両方のハイパーバイザーに root で入れる状態だった。2026-11-06 の見直しで気づき、`tag:agent` を作って人の権限から外した。エージェントから届くのは grants で列挙した 2つ(エージェント同士の SSH と、PC 上の 1サービス)だけ。同じ日に、エージェントの CT を lan から dev に移している。

### ACL のテスト

ポリシーには `tests` を書いてある。保存するたびに、Tailscale が次を検査する。

- `tag:agent` から Proxmox の 22 と 8006、PC のリモートデスクトップとファイル共有、スマホ、exit node に届かない
- `tag:router` から管理系のポートに届かない
- 持ち主から Proxmox とエージェントの管理ポートに届く(締め出していない)

ACL は書き間違えると、黙って穴が開くか、自分が締め出される。テストはどちらも保存の時点で止める。

### SSH ポリシー

| 送り元 / 宛先 | 動作 | 補足 |
|---|---|---|
| 人の端末 / 自分の端末 | `check`(12時間) | 再認証を挟む |
| 人の端末 / Proxmox, dev | `accept` | 日々の運用で毎回確認しない。その代わり「人の端末」に入るものを絞った |
| スマホ / Proxmox(root) | `accept` | タグ付きの端末は `check` にできない。届くポートを 22 と 8006 に限定して補う |

## 匿名の出口

持ち歩く端末(Android、iPad、Linux のノート PC)の通信を Mullvad から出しつつ、Tailscale で家の lan と dev にも入れるようにしている。

| 方式 | 身元の分離 | 採否 |
|---|---|---|
| Tailscale の Mullvad アドオン | 誰がどの Mullvad サーバを使ったかが Tailscale に残る | 不採用 |
| 端末ごとに Mullvad アプリ | 良い | 不採用。Android は VPN を 1つしか使えず、Tailscale と併用できない |
| 自宅の exit node → ルーター → Mullvad | 良い。Mullvad とはアカウント番号だけで契約し、Tailscale には Mullvad の利用が残らない | 採用 |

Mullvad の WireGuard 鍵はルーターの 1台分だけで済み、どの端末も exit node を選ぶだけで同じ出口を使える。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/anon-exit-dark.svg">
  <img src="../assets/anon-exit-light.svg" alt="anonymous exit path">
</picture>

- 振り分けは送り元のアドレス(src)ではなく、入ってきたインターフェース(iif)で書いている。src で書くと、ルーター自身が anon 側のアドレスから返す応答(DHCP など)まで WireGuard に流れる。
- table 30 の規則の直後に、同じ条件の `unreachable` を置いた。トンネルが落ちて table 30 の経路が消えても、通信は WAN に流れずにここで捨てられる。
- WireGuard のインターフェースは経路を自動で入れない(`route_allowed_ips=0`)。ルーター自身や lan の通信が Mullvad に流れないようにするため。

### kill switch

本体はファイアウォールの forwarding。anon から出られるのは mullvad の zone だけで、anon から wan、anon から lan の forwarding は作っていない。

構築時の受け入れ試験(2026-09-25):

| 試験 | 結果 |
|---|---|
| exit node から Mullvad の判定サイトを確認 | Mullvad 経由と判定 |
| スマホ(携帯回線)で Mullvad の確認ページ | Mullvad 経由。DNS 漏れなし。WebRTC に出るのは tailnet 内部のアドレスと Mullvad のアドレスのみ |
| IPv6 | exit node から IPv6 で外に出られない。家の中の端末でも漏れなし |
| ルーターで WireGuard を 30秒落とす | exit node から外に一切出られない。戻すと自動で復帰 |
| exit node から Proxmox、ルーター、PC、dev へ | すべて遮断 |
| exit node から tailnet の各ノードへ | すべて遮断(ACL) |

### Mullvad サーバの自動切り替え

使っていたサーバが止まったこと(2026-10-30)をきっかけに作った。

- ルーターの cron で 5分ごとに、WireGuard の最後の handshake からの経過時間を見る
- 300秒を超えた状態が 2回続いたら、リストの次のサーバに切り替える(4台)
- 切り替え後 900秒は次の自動切り替えをしない
- 切り替えたら syslog に残し、ntfy で通知する
- 設定ファイルの控えも書き換える。古い控えを再適用して止まったサーバに戻る事故を防ぐため

Mullvad の鍵はデバイスごとで、どのサーバでも同じ鍵が使える。切り替えに Mullvad 側の操作はいらない。

### 端末側の設定

| 端末 | 設定 |
|---|---|
| Android | 常時接続 VPN と「VPN なしの接続をブロック」。exit node は常にオン、LAN へのアクセスはオフ |
| iPad | VPN On Demand |
| Linux のノート PC | 5分ごとに exit node の状態を確認し、外れていたら通知するスクリプト |

exit node の CT は Tailscale のログ送信を止めている(`--no-logs-no-support`)。

### 残っているリスク

- exit node が 1台。pve-01 が止まると持ち歩く端末はインターネットに出られない(漏れはしない)。冗長化はまだ設計していない([08](08-roadmap.md))。
- 実験端末(`tag:key2`)向けにだけ、ルーターを予備の出口として自動承認するポリシーがある(ルーターはまだ exit node を広告していない)。Mullvad への振り分けは anon から入った通信にしかかからないので、ルーターを出口にすると Mullvad ではなく自宅の回線から出る。持ち歩く端末の grant には、ルーターを経由先として入れていない。
- Mullvad からは、トンネルの接続元として自宅の共有 IPv4 アドレスが見える。
- Tailscale からは、端末と exit node の接続のメタデータが見える(行き先と中身は見えない)。
- 外出先では中継サーバ経由になることがある。実用上は問題ないと判断した。
- WebRTC で tailnet の内部アドレスがブラウザのフィンガープリントの材料になりうる。ブラウザ側で止める。
