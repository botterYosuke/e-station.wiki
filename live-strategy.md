# ライブ戦略実行

e-station の **Live 戦略実行** は、NautilusTrader の `TradingNode` を live モードで起動し、立花証券 e支店のリアルタイムストリームに直接つなぐ機能です。REPLAY で検証した戦略を、同じ `.py` ファイルのまま本番ストリームで動かせます。

> **⚠️ 自己責任**: 戦略コードは立花証券の認証情報と同じプロセスで動きます。バグによる誤発注・損失はユーザーの責任です。`TACHIBANA_ALLOW_PROD=1` を設定しない限り本番には飛びません。

---

## 最初に押さえること

- **`--mode live` で起動**した e-station engine に対して実行する
- `LiveSession.run()` が blocking で呼び出せる（`stop()` で停止）
- 引数で **`max_qty`（最大注文株数）** と **`max_notional_jpy`（最大想定代金）** を必須指定する
- GUI 未使用の in-process 実行と、GUI 起動済みの attach 実行を自動選択する
- IPC イベント: `EngineStarted` → `ExecutionMarker`（約定ごと）→ `LiveBuyingPower`（約定後 push）→ `EngineStopped`
- UI の **Live 戦略余力パネル** に `LiveBuyingPower` がリアルタイム反映される

---

## 前提

| 項目 | 確認方法 |
|---|---|
| 立花証券の API トークンが有効 | `LiveSession().login()` が成功する |
| 第二暗証番号が設定済み | `LiveSession(second_password="...")` で渡すか、GUI の `SetSecondPassword` で設定済み |
| engine が live モードで起動中 | `cargo run -- --mode live` |
| `uv sync` 済み | `uv run python -c "import engine"` がエラーにならない |

---

## クイックスタート

### Python helper から（推奨）

```python
from engine.replay_session import LiveSession

with LiveSession(second_password="1234") as s:
    s.login()
    s.run(
        instrument_id="8306.T",
        strategy_file="examples/strategies/live_sample.py",
        max_qty=100,
        max_notional_jpy=500_000,
        on_event=lambda evt: print(evt),
    )
```

- `login()` が成功すると `VenueReady` イベントが返る
- `run()` は blocking（`EngineStopped` を受信するまで返らない）
- `stop()` を別スレッドから呼ぶと graceful stop

### 停止

```python
import threading

def _timer():
    time.sleep(60)   # 60 秒後に停止
    s.stop()

threading.Thread(target=_timer, daemon=True).start()
s.run(...)
```

または `Ctrl-C` で `KeyboardInterrupt → stop()` が走ります。

---

## ライブ戦略ファイルを書く

REPLAY の戦略と互換性があります。**同じ `.py` ファイルを live と replay の両方で動かせます**。

### 最小の例

```python
from nautilus_trader.trading.strategy import Strategy
from nautilus_trader.model.data import TradeTick
from nautilus_trader.model.identifiers import InstrumentId
from nautilus_trader.model.enums import OrderSide, TimeInForce

class MyLiveStrategy(Strategy):
    def __init__(self, *, instrument_id: str, lot_size: int = 100):
        super().__init__()
        self.instrument_id = InstrumentId.from_str(instrument_id)
        self.lot_size = lot_size
        self.entered = False

    def on_start(self):
        self.subscribe_trade_ticks(self.instrument_id)

    def on_trade_tick(self, tick: TradeTick):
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
| `on_start` で `subscribe_trade_ticks` を呼ぶ | live では TradeTick を中心に使う（板履歴は非対応） |
| `on_order_book_*` / `on_quote_tick` は使わない | 現時点未対応。ロード時に warning が出る |

### サンプル

| ファイル | 内容 |
|---|---|
| [`examples/strategies/live_sample.py`](https://github.com/botterYosuke/e-station/blob/main/examples/strategies/live_sample.py) | E2E 確認用のシンプルな live サンプル |

---

## パラメータ一覧

| パラメータ | 型 | 説明 |
|---|---|---|
| `instrument_id` | `str` | 取引対象銘柄 ID（例: `"8306.T"`） |
| `strategy_file` | `str` | 戦略ファイルのパス |
| `max_qty` | `int` | 最大注文株数（必須） |
| `max_notional_jpy` | `int` | 最大想定代金・円（必須） |
| `on_event` | `Callable[[dict], None]` | IPC イベントのコールバック（省略可） |
| `strategy_init_kwargs` | `dict \| None` | 戦略クラスの `__init__` に渡す kwargs |
| `strategy_id` | `str` | 戦略識別子（デフォルト: `"live-strategy"`） |

---

## IPC イベント

| イベント | タイミング | 主なフィールド |
|---|---|---|
| `EngineStarted` | 戦略起動直後 | `strategy_id`, `account_id`, `ts_event_ms` |
| `ExecutionMarker` | 約定ごと | `strategy_id`, `instrument_id`, `side`, `price`, `qty`, `ts_event_ms` |
| `LiveBuyingPower` | 約定後（最大 1回/秒） | `strategy_id`, `cash`, `buying_power`, `equity`, `ts_event_ms` |
| `EngineStopped` | 停止完了 | `strategy_id`, `ts_event_ms` |
| `Error` | 起動失敗・設定不備 | `code`, `message` |
| `SecondPasswordRequired` | 第二暗証番号が未設定 | `request_id` |

### エラーコード

| `code` | 原因 |
|---|---|
| `invalid_config` | `max_qty` / `max_notional_jpy` 未指定、または不正な値 |
| `warm_up_failed` | CLMOrderList 取得失敗（未決注文の復元に失敗） |
| `invalid_state` | live 状態ではない engine に StartEngine を送った |

---

## 安全装置

| 装置 | 動作 |
|---|---|
| `max_qty` 未指定 | `invalid_config` エラーを返し起動しない |
| `max_notional_jpy` 未指定 | `invalid_config` エラーを返し起動しない |
| 第二暗証番号が未設定 | `SecondPasswordRequired` を返し起動しない（env 変数不使用） |
| 市場閉場時刻に発注 | `order_denied` を返す（`is_market_open()` ガード） |
| FD queue 満杯 | フレームをドロップして warning ログを出す（エンジンは継続） |
| `TACHIBANA_ALLOW_PROD` 未設定 | 本番への注文送信をブロック |

---

## GUI との連携

live モードで e-station を起動していれば、`LiveBuyingPower` イベントが **Live 戦略余力パネル** にリアルタイム反映されます。

表示内容:
- **ライブ戦略余力**: `cash`（現金）
- **ライブ戦略評価額**: `equity`（評価額）

LiveBuyingPower は約定後に立花 API から取得し、**最大 1回/秒** で push されます（デバウンス済み）。

---

## in-process vs attach

`ReplaySession` と同様に、engine の有無を自動検出します。

| 経路 | 条件 | 動作 |
|---|---|---|
| **attach** | GUI が `--mode live` で起動済み | GUI チャートと event stream を共有 |
| **in-process** | engine 未起動 | helper プロセス内で `NautilusRunner` を直接起動 |

`--mode {auto,attach,inprocess}` で強制指定も可能です。

---

## replay との違い

| 項目 | live 戦略 | replay |
|---|---|---|
| 起動モード | `--mode live` | `--mode replay` |
| データ供給 | 立花ストリーム（リアルタイム） | 明示ロード（J-Quants 過去データ） |
| 注文 | 実口座（または TACHIBANA_ALLOW_PROD=0 でブロック） | 仮想 |
| 買付余力 | `LiveBuyingPower`（API から取得） | 仮想ポートフォリオ |
| 決定論性 | なし（市場次第） | 保証（同一入力 → ビット一致） |
| 速度制御 | なし（リアルタイム） | `1x / 10x / 100x` |
| 安全装置 | `max_qty` / `max_notional_jpy` 必須 | `initial_cash` 必須 |

---

## よくある問題

### `SecondPasswordRequired` が返ってくる

`LiveSession(second_password="...")` で渡すか、GUI の `SetSecondPassword` で設定してから再実行してください。env 変数（`TACHIBANA_SECOND_PASSWORD` 等）は使いません。

### `invalid_config` が返ってくる

`max_qty` と `max_notional_jpy` が両方指定されているか確認してください。どちらか一方でも `None` だとエラーになります。

### `warm_up_failed` が返ってくる

起動時に CLMOrderList（未決注文リスト）の取得に失敗しました。立花 API のセッションが有効か、ネットワーク接続を確認してください。

### `EngineStarted` が来ない

`Error` イベントが先に届いていないか確認してください。`on_event` コールバックで全イベントをログに残すと原因が分かりやすくなります。

### attach mode が成立しない

- GUI が `--mode live` で起動しているか確認する
- `engine-session.json`（`%APPDATA%\flowsurface\`）の `pid` が生存しているか確認する
- `SCHEMA_MAJOR` が Python / Rust 双方で一致しているか確認する（`/ipc-schema-check` で検証できます）
