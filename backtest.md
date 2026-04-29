# バックテスト

e-station の REPLAY モードを使うと、J-Quants の過去データで **自分で書いた戦略** を検証できます。  
実行経路は 2 通りあります。

| 経路 | 呼び方 | 向いている場面 |
|---|---|---|
| `start_backtest_replay()` | **headless 版** | 数値結果だけ欲しい、CI に組み込みたい |
| Rust UI + `POST /api/replay/load` | **UI 版** | チャートで戦略の動きを目視したい |

---

## 戦略ファイルを書く

### 最小の例

`examples/strategies/buy_and_hold.py` をコピーして出発点にするのが最も簡単です。

```python
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model.data import Bar, BarType
from nautilus_trader.model.enums import OrderSide, TimeInForce
from nautilus_trader.model.identifiers import InstrumentId
from nautilus_trader.trading.strategy import Strategy

class MyStrategy(Strategy):
    def __init__(self, *, instrument_id: str, lot_size: int = 100):
        super().__init__(config=StrategyConfig(strategy_id="my-strategy"))
        self.instrument_id = InstrumentId.from_str(instrument_id)
        self.lot_size = lot_size
        self.entered = False

    def on_start(self):
        bar_type = BarType.from_str(f"{self.instrument_id}-1-DAY-MID-EXTERNAL")
        self.subscribe_bars(bar_type)

    def on_bar(self, bar: Bar):
        if self.entered:
            return
        order = self.order_factory.market(
            instrument_id=self.instrument_id,
            order_side=OrderSide.BUY,
            quantity=self.instrument.lot_size,
            time_in_force=TimeInForce.DAY,
        )
        self.submit_order(order)
        self.entered = True
```

### 規約

| 規約 | 理由 |
|---|---|
| `Strategy` 派生クラスをファイル中に **1 つだけ** 定義する | 2 個以上あると `StrategyLoadError` で reject される |
| `__init__` は **keyword arguments のみ** にする | `strategy_init_kwargs` JSON でそのまま渡せるようにするため |
| `on_start` で `subscribe_bars` か `subscribe_trade_ticks` を呼ぶ | 呼ばないとデータが届かない |
| `on_order_book_*` / `on_quote_tick` は使わない | J-Quants に板履歴がなく replay では呼ばれない（ロード時に warning が出る） |

### 使えるサンプル

| ファイル | 内容 |
|---|---|
| [`examples/strategies/buy_and_hold.py`](../../examples/strategies/buy_and_hold.py) | 最初の Bar で 1 lot 買い → ホールド |
| [`examples/strategies/sma_cross.py`](../../examples/strategies/sma_cross.py) | SMA(short) × SMA(long) クロスで成行エントリー / クローズ |

ロード単体の動作確認:

```bash
uv run python -c "
from pathlib import Path
from engine.nautilus.strategy_loader import load_strategy_from_file
s = load_strategy_from_file(Path('examples/strategies/sma_cross.py'), {'instrument_id': '1301.TSE'})
print(type(s).__name__)
"
```

`SmaCrossStrategy` と表示されれば OK です。

---

## headless 版（Python 単体）

UI を起動せず Python だけでバックテストを完結させます。  
同一入力に対して結果がビット一致することが保証されています（決定論性）。

### 実行例

```bash
uv run python docs/example/run_buy_and_hold_backtest.py
```

### 出力例

```
=== BuyAndHold backtest: 7203.TSE 2024-01-01..2024-12-31 granularity=Daily ===
[EVENT] EngineStarted {'strategy_id': 'buy-and-hold', ...}
[EVENT] ReplayDataLoaded {'bars_loaded': 245, ...}
[EVENT] EngineStopped {'final_equity': '736500', ...}

=== RESULT ===
  elapsed       : 5.03 sec
  bars_loaded   : 245
  initial_cash  : 1,000,000 JPY
  final_equity  : 736,500 JPY
  PnL           : -263,500 JPY (-26.35%)
  fills         : 1 件 @ ['3015.0']
```

### パラメータの変え方

`docs/example/run_buy_and_hold_backtest.py` の冒頭を編集します。

```python
INSTRUMENT_ID = "7203.TSE"   # "1301.TSE" など（5桁銘柄コードの末尾0を除いた4桁.TSE）
GRANULARITY   = "Daily"      # "Daily" | "Minute" | "Trade"
START_DATE    = "2024-01-01"
END_DATE      = "2024-12-31"
INITIAL_CASH  = 1_000_000    # 円建て
```

自分の戦略ファイルを使いたい場合は `load_strategy_from_file()` で直接呼べます。

```python
from pathlib import Path
from engine.nautilus.strategy_loader import load_strategy_from_file

strategy = load_strategy_from_file(
    Path("examples/strategies/sma_cross.py"),
    {"instrument_id": "7203.TSE", "short": 5, "long": 20},
)
```

---

## UI 版（Rust UI + HTTP API）

Python エンジンと Rust UI を起動し、`POST /api/replay/load` でデータを投入します。  
ロード後に以下の pane が自動生成されます。

- Kline（ローソク足）pane
- Time & Sales pane
- REPLAY 注文一覧 pane
- REPLAY 買付余力 pane

### 前提

| 項目 | 確認方法 |
|---|---|
| `cargo build --release` 済み | `target/release/flowsurface.exe` が存在する |
| `uv sync` 済み | `uv run python -c "import engine"` がエラーにならない |
| `S:/j-quants/` にデータがある | `ls S:/j-quants/*.csv.gz` でファイルが見える |

### 起動

```bash
cargo run -- --mode replay
```

### 戦略ファイルを指定する

データロードと戦略起動は **2 ステップ**です。

**ステップ 1: データだけロード**（`POST /api/replay/load`）

```bash
curl -X POST http://127.0.0.1:9876/api/replay/load ^
  -H "Content-Type: application/json" ^
  -d "{\"instrument_id\":\"7203.TSE\",\"start_date\":\"2024-01-01\",\"end_date\":\"2024-12-31\",\"granularity\":\"Daily\"}"
```

**ステップ 2: 戦略を指定してバックテスト開始**（`POST /api/replay/start`）

```bash
curl -X POST http://127.0.0.1:9876/api/replay/start ^
  -H "Content-Type: application/json" ^
  -d "{\"instrument_id\":\"7203.TSE\",\"start_date\":\"2024-01-01\",\"end_date\":\"2024-12-31\",\"granularity\":\"Daily\",\"strategy_id\":\"user-defined\",\"initial_cash\":\"1000000\",\"strategy_file\":\"examples/strategies/sma_cross.py\",\"strategy_init_kwargs\":{\"instrument_id\":\"7203.TSE\",\"short\":5,\"long\":20,\"lot_size\":100}}"
```

> **注意**: `strategy_file` は `/api/replay/start` に渡します。`/api/replay/load` はデータ件数確認のみで戦略を受け付けません。

### スクリプトから一括実行する場合

```bash
uv run python docs/example/run_buy_and_hold_backtest_with_ui.py
```

```
[1/5] Python エンジン起動 (port=19876)
[2/5] Rust UI 起動 (--mode replay)
[3/5] /api/replay/status 待機 → OK
[4/5] POST /api/replay/load → HTTP 200 in 8.78s
         bars_loaded=245
         Rust UI に pane が自動生成
[5/5] POST /api/replay/control (speed=100x) → HTTP 200
```

### 速度の目安

| `speed` | 向いている用途 |
|---|---|
| `1` | ローソクの動きをリアルタイムで目で追う |
| `10` | 数分で 1 日分を流す |
| `100` | 1 年分を短時間で一気に回す |

---

## 2 経路の比較

| 項目 | headless 版 | UI 版 |
|---|---|---|
| Rust UI | 起動しない | 起動する（ウィンドウが開く） |
| 仮想時刻 | wall clock 非参照 | wall-clock pacing |
| 決定論性 | 保証（同一入力 → ビット一致） | pacing により保証しない |
| 速度 | 最速（1ヶ月分 < 60s） | multiplier 依存 |
| 用途 | 数値検証・CI | 目視・体感確認 |
| 戦略指定 | コードから直接 | UI ダイアログ or HTTP body |

---

## 現時点の制約

### 板情報は使えない

J-Quants に板履歴がないため、`replay` モードでは `OrderBook` / `QuoteTick` を提供しません。  
`on_order_book_*` / `on_quote_tick` を定義した戦略ファイルをロードすると warning が出ます（ブロックはしない）。

### パラメータ入力 UI がない

`strategy_init_kwargs` は現時点で HTTP body に JSON を直書きする形です。  
フォーム UI は今後のフェーズで対応予定です。

### 自己責任

戦略コードはエンジンと **同じプロセス内** で実行されます。  
バグによる誤発注・暴走・想定外の損失はユーザーの責任です（詳細は [README の「戦略は自己責任」](../../README.md#戦略は自己責任) を参照）。

---

## よくある問題

### StrategyLoadError が出た

ロード時に UI バナーまたはログに traceback が表示されます。主な原因:

| 原因 | 対処 |
|---|---|
| `Strategy` 派生クラスが 0 個 | クラス定義を追加し、`Strategy` を継承しているか確認 |
| `Strategy` 派生クラスが 2 個以上 | 1 ファイル 1 クラスに整理する |
| 構文エラー | traceback の行番号を確認して修正 |
| `__init__` の引数が合わない | `strategy_init_kwargs` のキー名を `__init__` の引数名と合わせる |

### `target/release/flowsurface.exe` が見つからない

```bash
cargo build --release
```

### 30 秒待っても API が応答しない

`FLOWSURFACE_ENGINE_TOKEN` とエンジン側の `--token` が一致していない可能性があります。  
スクリプトは `dev-token` を使っているため、手動起動エンジンのトークンと合わせてください。

### `S:/j-quants/` が見つからない

スクリプト内の `BASE_DIR` を実際のパスに変更してください。  
テスト用 fixtures で動作確認したい場合は `python/tests/fixtures` を指定し、銘柄を `1301.TSE` にすると動作します。
