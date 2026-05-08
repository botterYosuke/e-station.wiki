# バックテスト

e-station の REPLAY モードを使うと、J-Quants の過去データで **自分で書いた戦略** を検証できます。  
実行経路は 2 通りあります。

| 経路 | 呼び方 | 向いている場面 |
|---|---|---|
| `python -m engine.replay_session run --mode inprocess` | **headless 版** | 数値結果だけ欲しい、CI に組み込みたい（GUI なし） |
| `python -m engine.replay_session run` | **Python helper 版** | スクリプトから駆動。GUI 起動済みなら attach してチャートも同時に動く |
| GUI `File > Replay を開始...` フォーム | **UI 版** | チャートで戦略の動きを目視したい（フォーム入力で完結） |

> Phase 8 でローカル HTTP API（ポート 9876）は完全廃止されました。`POST /api/replay/...` 経由のフローは使えません。

---

## 戦略ファイルを書く

### 最小の例

`examples/test_strategy_daily.py` をコピーして出発点にするのが最も簡単です。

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
| [`examples/test_strategy_daily.py`](https://github.com/botterYosuke/e-station/blob/main/examples/test_strategy_daily.py) | 最初の Bar で 1 lot 買い → ホールド |

ロード単体の動作確認:

```bash
uv run python -c "
from pathlib import Path
from engine.nautilus.strategy_loader import load_strategy_from_file
s = load_strategy_from_file(Path('examples/test_strategy_daily.py'), {'instrument_id': '1301.TSE'})
print(type(s).__name__)
"
```

`BuyAndHoldStrategy` と表示されれば OK です。

---

## headless 版（Python 単体）

UI を起動せず Python だけでバックテストを完結させます。  
`--mode inprocess` を指定すると GUI が無い状態でも engine を直接起動します。

### 実行例

```bash
uv run python -m engine.replay_session run \
    --strategy examples/test_strategy_daily.py \
    --instrument 7203.TSE \
    --start 2024-01-01 \
    --end 2024-12-31 \
    --granularity Daily \
    --initial-cash 1000000 \
    --mode inprocess
```

### パラメータの変え方

CLI 引数で直接指定します。

| 引数 | 説明 | 例 |
|---|---|---|
| `--instrument` | 銘柄 ID（5桁コード末尾0除去）| `1301.TSE` |
| `--granularity` | `Daily` / `Minute` / `Trade` | `Daily` |
| `--start` / `--end` | 期間（ISO8601） | `2024-01-01` |
| `--initial-cash` | 初期資金（円） | `1000000` |

自分の戦略ファイルを使いたい場合は `load_strategy_from_file()` で直接呼べます。

```python
from pathlib import Path
from engine.nautilus.strategy_loader import load_strategy_from_file

strategy = load_strategy_from_file(
    Path("examples/test_strategy_daily.py"),
    {"instrument_id": "7203.TSE", "lot_size": 100},
)
```

---

## Python helper 版 / UI 版（GUI + helper）

Phase 8 以降、UI 経由のバックテストは次の 2 通りです。

### A. GUI フォームから（最短）

1. `cargo run -- --mode replay` で Rust UI を起動
2. `File > Replay を開始...` メニューを選ぶ
3. ダイアログで `instrument_id` / `start_date` / `end_date` / `granularity` / `strategy_file` / `initial_cash` を入力して `[開始]`
4. ロード成功後、以下の pane が自動生成される
   - Kline（ローソク足）pane
   - Time & Sales pane
   - REPLAY 注文一覧 pane
   - REPLAY 買付余力 pane

### B. Python helper から（GUI 起動済み or なし）

GUI が既に起動していれば helper は **attach mode** で接続し、チャートと event stream を共有します。GUI が居なければ **in-process mode** で helper プロセス内で完結します（どちらも同じ API）。

> attach mode の人手確認手順（pane 自動生成・bar 蓄積・session ファイル削除など
> の観測点チェックリスト）は [python/tests/test_replay_session_attach_manual_smoke.md](https://github.com/botterYosuke/e-station/blob/main/python/tests/test_replay_session_attach_manual_smoke.md) にあります。

```bash
uv run python -m engine.replay_session run \
    --strategy examples/test_strategy_daily.py \
    --instrument 7203.TSE \
    --start 2024-01-01 \
    --end 2024-12-31 \
    --granularity Daily \
    --initial-cash 1000000
```

Python コードから組み込む例：

```python
from engine.replay_session import ReplaySession

with ReplaySession() as s:
    s.load("7203.TSE", "2024-01-01", "2024-12-31")
    s.run(
        strategy_file="examples/test_strategy_daily.py",
        on_event=print,
        initial_cash=1_000_000,
        strategy_init_kwargs={"instrument_id": "7203.TSE", "lot_size": 100},
    )
    print(s.portfolio)
```

### 前提

| 項目 | 確認方法 |
|---|---|
| `cargo build --release` 済み（GUI を使う場合） | `target/release/flowsurface.exe` が存在する |
| `uv sync` 済み | `uv run python -c "import engine"` がエラーにならない |
| `S:/j-quants/` にデータがある | `ls S:/j-quants/*.csv.gz` でファイルが見える |
| attach mode を使う場合 | engine 起動時に `engine-session.json` が `%APPDATA%\flowsurface\` に書かれる（自動） |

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
| 戦略指定 | コードから直接 | GUI フォーム or `ReplaySession.run(strategy_file=...)` |

---

## 現時点の制約

### 板情報は使えない

J-Quants に板履歴がないため、`replay` モードでは `OrderBook` / `QuoteTick` を提供しません。  
`on_order_book_*` / `on_quote_tick` を定義した戦略ファイルをロードすると warning が出ます（ブロックはしない）。

### 自己責任

戦略コードはエンジンと **同じプロセス内** で実行されます。  
バグによる誤発注・暴走・想定外の損失はユーザーの責任です（詳細は [README の「戦略は自己責任」](https://github.com/botterYosuke/e-station/blob/main/README.md#戦略は自己責任) を参照）。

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

### attach mode が成立せず常に in-process になる

helper は `ws://127.0.0.1:19876/` を probe して engine の存在を確認します。失敗時は in-process にフォールバックする仕様です。次を確認してください。

- GUI（または手動 `python -m engine ...`）が起動済みか
- `engine-session.json` が `%APPDATA%\flowsurface\` に存在し、書かれた `pid` が生存しているか
- 手動エンジンを使う場合は `FLOWSURFACE_ENGINE_TOKEN` が `--token` と一致しているか
- `SCHEMA_MAJOR` が一致しているか

### `S:/j-quants/` が見つからない

環境変数 `JQUANTS_DIR` を実際のパスに設定してください。

```bash
JQUANTS_DIR="D:/my-jquants-data" uv run python -m engine.replay_session run ...
```

Python コードから使う場合は `ReplaySession(jquants_dir="D:/my-jquants-data")` で渡せます。  
テスト用 fixtures で動作確認したい場合は `python/tests/fixtures` を指定し、銘柄を `1301.TSE` にすると動作します。
