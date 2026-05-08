# Orders

e-station の注文まわりは、**live** と **replay** で役割がはっきり分かれています。

## 先に要点

| モード | 注文の意味 |
|---|---|
| **live** | 立花証券 e支店に対する実注文 |
| **replay** | 検証用の仮想注文 |

同じ「注文 UI」に見えても、裏側の扱いは別物です。

## 注文の入口

Phase 8 でローカル HTTP 注文 API（`POST /api/order/submit` など）は完全廃止されました。現在のサポート経路は次の 2 つです。

| 経路 | 用途 |
|---|---|
| **GUI の Order Entry / Order List ペイン** | 通常の手動発注。本番運用は GUI を推奨 |
| **Python `LiveSession`**（`engine.replay_session.LiveSession`） | pytest / E2E スモークなど自動化用途 |

`LiveSession` は GUI 起動済みなら attach mode、なければ in-process mode で動きます。本番運用としての helper 経由発注は明示的に非サポートで、テスト用途に限ります。

```python
from engine.replay_session import LiveSession

with LiveSession(venue="tachibana", demo=True) as s:
    s.login()  # demo は env / engine 側保存済み credential を使う
    # submit/modify/cancel は Phase 8.3 で順次追加
```

## live 注文

live モードでは、立花証券向けの注文系パネルを使います。

主なパネル:

- **Order Entry**: 新規注文入力
- **Order List**: 注文一覧
- **Buying Power**: 買付余力 / 口座情報の確認

想定する使い方:

1. `--mode live` で起動
2. 立花証券のログイン状態を用意
3. 銘柄観測用ペインの横に `Order Entry` を開く
4. 約定や状態確認は `Order List` と `Buying Power` で追う

## replay 注文

replay モードでは、注文は **`venue="replay"`** として扱われます。

特徴:

- 実際の証券 API には送られない
- REPLAY 専用の注文一覧に分離表示される
- 買付余力も REPLAY 専用の仮想ポートフォリオから計算される

REPLAY 用パネル:

- **Order List (REPLAY)**: セッション中の仮想注文を確認
- **Buying Power (REPLAY)**: cash / equity / buying power の確認

> REPLAY パネルには `⏪ REPLAY` バナーが表示され、live 用の注文一覧と混ざらないようになっています。

## REPLAY でできないこと

- **取消**
- **訂正**
- live 口座の状態と同一視すること

REPLAY 注文は「検証の痕跡を残す」ことが主目的なので、live 注文フローの完全再現ではありません。

## 使い分けのおすすめ

### live で使う構成

- `Kline Chart`
- `DOM/Ladder`
- `Order Entry`
- `Order List`
- `Buying Power`

### replay で使う構成

- `Kline Chart`
- `Time & Sales`
- `Order List (REPLAY)`
- `Buying Power (REPLAY)`
- `ReplayControl`

## 安全面の考え方

e-station の注文系は、もともと「観測系 UI」と密接に並べて使う前提です。  
そのため、ブローカー専用ツールのように発注だけを最短化する思想ではなく、**見ながら出す** ための設計に寄っています。

競合ツールが強い領域:

- HYPER SBI 2: 発注画面の多さ、板発注、証券会社内 UX の完成度
- マネックストレーダー: スピード注文、マルチ気配、ランキング
- kabuステーション / ネットストック・ハイスピード: ブローカー密着の執行導線

e-station が狙う補完領域:

- Heatmap / Footprint / DOM と同じ作業面で注文判断すること
- REPLAY と live で似た思考動線を保つこと
- 実運用前に同じ画面思想で検証できること
