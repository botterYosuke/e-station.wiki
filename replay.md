# Replay

e-station の REPLAY は、単なるチャート再生ではなく、**NautilusTrader ベースの再生エンジン**と **デスクトップ UI** をつないだ検証モードです。

## 最初に押さえること

- REPLAY は **`--mode replay` で起動**する
- データは画面操作ではなく **`/api/replay/load`** から投入する
- 読み込み後、Candle / Time & Sales / REPLAY 注文一覧 / REPLAY 買付余力が自動生成される
- 速度は `ReplayControl` ペインまたは **`/api/replay/control`** で切り替える
- **戦略ファイル `strategy_file` は `/api/replay/start` の必須パラメータ**（省略・空文字は 400）
- 同時に扱える銘柄は **最大 4 件**（`MAX_REPLAY_INSTRUMENTS = 4`）
- `/api/replay/control` は現状 **`action="speed"` のみ**サポート（pause / resume は未実装）
- `ReplayControl` ペインは現時点で **永続化されない**（再起動すると消える）
- replay モードは `saved-state.json` を **読みも書きもしない**（live のレイアウトを汚さない）

## 起動

```bash
cargo run -- --mode replay
```

## データの読み込み

代表的な流れは次のとおりです。

```bash
curl -X POST http://127.0.0.1:9876/api/replay/load ^
  -H "Content-Type: application/json" ^
  -d "{\"instrument_id\":\"7203.TSE\",\"start_date\":\"2024-01-01\",\"end_date\":\"2024-03-31\",\"granularity\":\"Daily\"}"
```

ポイント:

- REPLAY API はローカル HTTP サーバー `127.0.0.1:9876` で受ける
- 同時に扱える銘柄は **最大 4 件**まで
- 読み込み成功時、UI 側で REPLAY 用ペイン生成が走る

## ユーザー戦略を使う

データロードと戦略起動は **2 ステップ**で行います。

```bash
# 1. データだけ読み込む
curl -X POST http://127.0.0.1:9876/api/replay/load ^
  -H "Content-Type: application/json" ^
  -d "{\"instrument_id\":\"7203.TSE\",\"start_date\":\"2024-01-01\",\"end_date\":\"2024-03-31\",\"granularity\":\"Minute\"}"

# 2. 戦略を指定してバックテスト開始
curl -X POST http://127.0.0.1:9876/api/replay/start ^
  -H "Content-Type: application/json" ^
  -d "{\"instrument_id\":\"7203.TSE\",\"start_date\":\"2024-01-01\",\"end_date\":\"2024-03-31\",\"granularity\":\"Minute\",\"strategy_id\":\"user-defined\",\"initial_cash\":\"1000000\",\"strategy_file\":\"examples/strategies/sma_cross.py\",\"strategy_init_kwargs\":{\"short\":5,\"long\":20,\"lot_size\":100}}"
```

> **注意**: `strategy_file` は `/api/replay/load` ではなく `/api/replay/start` に渡します。
> `/api/replay/load` はデータの件数確認のみを行い、戦略は受け付けません。

### 戦略ファイルの書き方

`nautilus_trader.trading.strategy.Strategy` を継承したクラスを **1 つだけ** 定義した `.py` ファイルを用意します。

```python
from nautilus_trader.trading.strategy import Strategy

class MyStrategy(Strategy):
    def on_bar(self, bar):
        ...
```

- `__init__` の引数は `strategy_init_kwargs` JSON で渡せます
- サンプルは [`examples/strategies/`](../../examples/strategies/) にあります（`buy_and_hold.py` / `sma_cross.py`）

### live/replay 互換のために気をつけること

- `on_trade_tick` / `on_bar` を中心に書く
- `on_order_book_*` / `on_quote_tick` は **replay では動かない**（ロード時に警告が出ます）
- `tick.aggressor_side` を意思決定に使わない（live と replay で精度が違います）

### ⚠️ 自己責任

戦略コードは立花証券の認証情報と同じプロセスで動きます。バグによる誤発注・損失はユーザーの責任です。`TACHIBANA_ALLOW_PROD=1` を設定しない限り本番には飛びません。

## 何が自動で出るか

1. 対象銘柄の **Kline ペイン**
2. 対象銘柄の **Time & Sales ペイン**
3. セッション共通の **REPLAY 注文一覧**
4. セッション共通の **REPLAY 買付余力**

これに加えて、自分で `ReplayControl` ペインを置くと速度変更がしやすくなります。

## 速度制御

### UI から

- `ReplayControl` ペインで `1x / 10x / 100x` を選ぶ
- 同ペインの「Strategy ファイルを選ぶ」ボタンから `.py` を指定して `start` できる
- `ReplayControl` ペインは現状 `saved-state.json` に保存されないため、再起動後はもう一度配置する必要がある

### HTTP API から

```bash
curl -X POST http://127.0.0.1:9876/api/replay/control ^
  -H "Content-Type: application/json" ^
  -d "{\"action\":\"speed\",\"multiplier\":10}"
```

> N1 スコープでは `/api/replay/control` は **`action="speed"` のみ**サポートしています。`pause` / `resume` などを送ると 400 で拒否されます。

## REPLAY 中の注文

REPLAY では実口座には送られず、**仮想注文**として処理されます。

特徴:

- `venue="replay"` の注文として live 注文と分離される
- 注文履歴は `tachibana_orders_replay.jsonl` に分かれて記録される
- 買付余力は実口座ではなく、REPLAY ポートフォリオから計算される

注意:

- REPLAY 注文一覧では **取消 / 訂正はできません**
- live の立花注文 API と同じ扱いにはならないため、検証用と割り切るのが基本です

## live との違い

| 項目 | live | replay |
|---|---|---|
| 起動 | `--mode live` | `--mode replay` |
| 目的 | 監視・実運用 | 検証・練習 |
| 注文 | 実口座 | 仮想 |
| 買付余力 | 実データ | 仮想ポートフォリオ |
| データ供給 | ストリーム購読 | 明示ロード |

## どう使うと強いか

### 裁量の振り返り

- 再生対象を 1 銘柄に絞る
- Kline と Time & Sales を並べる
- 必要に応じて仮想注文を入れる

### パターンの反復練習

- 同じ条件の銘柄を複数ロードする
- 比較よりも「1 銘柄を何回も回す」構成にすると判断癖が見えやすい

### 外部スクリプト連携

- `/api/replay/load`
- `/api/replay/control`
- `/api/replay/portfolio`
- `/api/replay/order`

この 4 本を中心にすれば、GUI を触らずに検証フローを回しやすいです。

Python スクリプトで一連の操作を自動化する方法は [バックテスト](backtest.md) を参照してください。
