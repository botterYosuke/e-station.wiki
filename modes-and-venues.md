# Modes & Venues

e-station を使ううえで一番混乱しやすいのは、**live / replay の違い** と **市場ごとの対応範囲**です。  
このページでは、それを 1 枚にまとめます。

## まず結論

| 軸 | live | replay |
|---|---|---|
| 目的 | リアルタイム監視・実運用 | 検証・振り返り・仮想売買 |
| 起動 | `--mode live` | `--mode replay` |
| データの入り方 | ストリーム購読 | メニューバー Replay コントロールバー / Python `ReplaySession.load(...)` |
| 注文 | 立花証券 live 注文 | `venue="replay"` の仮想注文 |
| 買付余力 | 実口座 | 仮想ポートフォリオ |

## モードの切り替え（GUI から）

ウィンドウ最下部のステータスバーにある **`● LIVE` / `● REPLAY` バッジをクリック**して切り替えます。`Ctrl+M`（macOS: `Cmd+M`）のキーボードショートカットも使えます。

| バッジ | 動作 |
|---|---|
| `● LIVE` をクリック | live → replay へ切替。engine を再起動して空ペイングリッドで待機状態にする |
| `● REPLAY` をクリック | replay → live へ切替。engine を再起動して接続を確立する |

**切り替え前に確認が入るケース:**

- live モードで **未保存の変更がある場合** → 「保存して続行 / 破棄 / キャンセル」ダイアログが出る
- live → replay で **未約定の立花注文が残っている場合** → 警告ダイアログが出る（切替はキャンセルできる）

切替時に engine プロセスが再起動します。切替完了まで数秒かかります。

**バッジが操作できないケース:**

- `● LIVE …` / `● REPLAY …`（`…` 付き）と表示されている場合は切替中または engine ビジー中です。完了まで待ってから再操作してください。

---

## 市場ごとの見え方

| 市場 / venue | live 監視 | live 注文 | replay | 補足 |
|---|---|---|---|---|
| **立花証券 e支店** | ✅ | ✅ | ✅ | 国内株軸。注文は立花、replay は仮想 |
| **Binance** | ✅ | — | ✅ | Flowsurface 系の観測面と相性が強い |
| **Bybit** | ✅ | — | 一部 | 主に観測用途 |
| **Hyperliquid** | ✅ | — | 一部 | 主に観測用途 |
| **OKX / MEXC** | ✅ | — | 一部 | コネクタ / データ対応に依存 |

## ペインごとの相性

| ペイン | live | replay |
|---|---|---|
| `Kline Chart` | ✅ | ✅ |
| `Time & Sales` | ✅ | ✅ |
| `Heatmap Chart` | ◎ | △ |
| `Footprint Chart` | ◎ | ○ |
| `DOM / Ladder` | ◎ | △ |
| `Comparison Chart` | ○ | ○ |
| `Order List / Buying Power` | 実口座 | 仮想口座 |

目安:

- **◎**: そのモードの主役
- **○**: 問題なく使いやすい
- **△**: 補助的。live ほどの意味は出にくい

## live で強いワークフロー

<p align="center">
  <img src="assets/flowsurface-dom.png" alt="live dom view" width="100%" />
</p>

- Kline で全体の位置を確認
- Heatmap / DOM で板の厚みを見る
- Time & Sales で成行フローを追う
- 必要なら立花の注文系パネルを横に置く

つまり live は、**読む → 判断する → 出す** の連続性が強いモードです。

## replay で強いワークフロー

<p align="center">
  <img src="assets/flowsurface-footprint.png" alt="replay oriented flow" width="100%" />
</p>

- 対象期間をロード
- Kline と Time & Sales を並べる
- 必要に応じて Footprint を追加する
- 仮想注文と REPLAY 買付余力で判断の癖を振り返る

replay は、**検証する / 反復する / 見直す** に寄ったモードです。

## e-station がハマる人

- ブローカー専用ツールの板や発注だけでは物足りない人
- Flowsurface 系の板可視化を国内株や replay にも持ち込みたい人
- NautilusTrader の検証基盤を、もう少し裁量寄りの UI で使いたい人

## 関連ページ

- [Getting Started](https://github.com/botterYosuke/e-station/wiki/getting-started)
- [Charts](https://github.com/botterYosuke/e-station/wiki/charts)
- [Replay](https://github.com/botterYosuke/e-station/wiki/replay)
- [Orders](https://github.com/botterYosuke/e-station/wiki/orders)
- [Settings](https://github.com/botterYosuke/e-station/wiki/settings)
