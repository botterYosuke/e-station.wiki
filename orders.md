# Orders

e-station の注文まわりは、**live** と **replay** で役割がはっきり分かれています。

## 先に要点

| モード | 注文の意味 |
|---|---|
| **live** | 立花証券 e支店に対する実注文 |
| **replay** | 検証用の仮想注文 |

同じ「注文 UI」に見えても、裏側の扱いは別物です。

## HTTP 注文 API

live 注文は UI 経由のほか、ローカル HTTP API からも操作できます。

| エンドポイント | 用途 |
|---|---|
| `POST /api/order/submit` | 新規発注 |
| `POST /api/order/modify` | 訂正 |
| `POST /api/order/cancel` | 個別取消 |
| `POST /api/order/cancel-all` | 全取消 |
| `GET  /api/order/list` | 注文一覧取得 |

> **`/api/order/submit` は既定で 503 を返します。** 本気で発注を有効化するときだけ `FLOWSURFACE_ORDER_GUARD_ENABLED=1` を設定して起動してください。誤操作防止のための明示的な opt-in です。

### よく出るエラーコード

| HTTP | コード | 状況 |
|---|---|---|
| 409 | `MARKET_CLOSED` | 立会時間外 |
| 429 | `RATE_LIMITED` | 単位時間あたりの発注上限超過 |
| 503 | `ORDER_GUARD_NOT_CONFIGURED` | `FLOWSURFACE_ORDER_GUARD_ENABLED=1` 未設定 |
| 503 | `REPLAY_MODE_ACTIVE` | `--mode replay` 起動中に live 発注 API を叩いた |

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
