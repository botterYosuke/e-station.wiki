# Replay

e-station の REPLAY は、単なるチャート再生ではなく、**NautilusTrader ベースの再生エンジン**と **デスクトップ UI** をつないだ検証モードです。

## 最初に押さえること

- REPLAY は **`--mode replay` で起動**する
- データ投入は **メニューバー上の Replay コントロールバー**（入力欄に直接入力）、もしくは **`python -m engine.replay_session run ...`** から行う
- 読み込み後、Candle / Time & Sales / REPLAY 注文一覧 / REPLAY 買付余力が自動生成される
- 再生制御（▶ 再生 / ⏸ 一時停止 / ⏭ Step+ / ⏮ Step- / ⏹ 停止）はメニューバー上のボタンで操作する
- 速度は `ReplayControl` ペイン、または Python helper の `ReplaySession.set_speed(...)` で切り替える
- 戦略ファイル（`.py`）は **Replay コントロールバーのファイル選択**、もしくは CLI の `--strategy` で必須指定する
- 同時に扱える銘柄は **最大 4 件**（`MAX_REPLAY_INSTRUMENTS = 4`）
- `ReplayControl` ペインは現時点で **永続化されない**（再起動すると消える）
- replay モードは `saved-state.json` を **読みも書きもしない**（live のレイアウトを汚さない）

> Phase 8 でローカル HTTP API（ポート 9876）は完全廃止されました。`curl POST /api/replay/...` 経由の起動経路は使えません。代わりに Replay コントロールバーか Python helper を使ってください。

## 起動

```bash
cargo run -- --mode replay
```

## データの読み込み

### A. GUI から（最短）

1. `cargo run -- --mode replay` で起動する（GUI が空ペイン状態で待機）
2. メニューバー下段（Replay コントロールバー）の入力欄に次を入力する
   - `銘柄` 例: `7203.TSE`
   - `開始` / `終了` 例: `2024-01-01` / `2024-03-31`
   - `粒度` `Daily` / `Minute` / `Trade`
   - 戦略ファイルボタンで `.py` を選択
   - `初期資金` 例: `1000000`
3. **`▶ 再生`** ボタンを押すと REPLAY 用ペインが自動生成され、tick が流れ始める

再生中は **`⏸ 一時停止`** / **`⏭ Step+`**（1 粒度分前進）/ **`⏮ Step-`**（1 粒度分後退）/ **`⏹ 停止`** で制御できる。

### B. Python helper / CLI から

GUI を起動しなくても Python だけで完結します。GUI が起動済みなら helper は **attach mode** で接続し、GUI のチャートも同時に動きます。

```bash
uv run python -m engine.replay_session run \
    --strategy examples/test_strategy_daily.py \
    --instrument 7203.TSE \
    --start 2024-01-01 \
    --end 2024-03-31 \
    --granularity Daily \
    --initial-cash 1000000
```

helper は起動時に `ws://127.0.0.1:19876/` を probe し、

- engine が居れば **attach mode**（GUI チャートと同じ event stream を共有）
- 居なければ **in-process mode**（helper プロセス内で `NautilusRunner` を直接起動）

を自動で選びます。`--mode {auto,attach,inprocess}` で強制指定も可能。

Python コードから組み込む場合：

```python
from engine.replay_session import ReplaySession

with ReplaySession() as s:
    s.load("7203.TSE", "2024-01-01", "2024-03-31")
    s.run(
        strategy_file="examples/test_strategy_daily.py",
        on_event=lambda evt: print(evt),
    )
    print(s.portfolio)
```

## ユーザー戦略を使う

### 戦略ファイルの書き方

`nautilus_trader.trading.strategy.Strategy` を継承したクラスを **1 つだけ** 定義した `.py` ファイルを用意します。

```python
from nautilus_trader.trading.strategy import Strategy

class MyStrategy(Strategy):
    def on_bar(self, bar):
        ...
```

- `__init__` の引数は GUI フォームの `strategy_init_kwargs`、または `ReplaySession.run(strategy_init_kwargs=...)` で渡せます
- サンプルは [`examples/`](https://github.com/botterYosuke/e-station/blob/main/examples/) にあります（`test_strategy_daily.py` (and variants `test_strategy_minute.py`, `test_strategy_trade.py`)）

### `SCENARIO` 定数で再現条件を戦略ファイルに埋め込む

戦略 `.py` に `SCENARIO` 定数を書くと、**「この .py 1 本」で replay を再現**できます。

```python
# examples/test_strategy_daily.py
from typing import TypedDict

class Scenario(TypedDict):
    schema_version: int
    instrument: str
    start: str
    end: str
    granularity: str
    initial_cash: int

SCENARIO: Scenario = {
    "schema_version": 1,
    "instrument": "1301.TSE",
    "start": "2025-01-06",
    "end": "2025-03-31",
    "granularity": "1m",
    "initial_cash": 1_000_000,
}

class MyStrategy(Strategy):
    ...
```

**利点:**

- CLI で `--instrument` / `--start` / `--end` を省略できる（`SCENARIO` が代わりに使われる）
- GUI の `File > 開く…` で `.py` を選ぶと Replay コントロールバーの入力欄に自動入力される
- git diff が綺麗で、戦略と条件がセットで管理できる

**CLI での使い方（`SCENARIO` があれば引数を省略できる）:**

```bash
# SCENARIO に instrument/start/end が書かれていれば引数不要
uv run python -m engine.replay_session run \
    --strategy examples/test_strategy_daily.py

# CLI 引数を渡した場合は SCENARIO より優先される
uv run python -m engine.replay_session run \
    --strategy examples/test_strategy_daily.py \
    --instrument 7203.TSE  # SCENARIO の instrument を上書き
```

**`上書き保存（Save）` / `名前を付けて保存…（Save As）` での書き戻し:**

GUI でフォームのフィールドを変更して保存すると、`.py` 内の `SCENARIO` ブロックだけが書き換えられます。戦略コード・コメント・import はそのまま保持されます。

| 操作 | 動作 |
|---|---|
| `Ctrl+S`（上書き保存） | 開いている `.py` の `SCENARIO` を更新する |
| `Ctrl+Shift+S`（名前を付けて保存） | `.py` をコピーして新パスに書き出す。コピー先の `SCENARIO` を新しい値で書き換える |

詳細は [ファイル操作](file-menu) を参照してください。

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
- `ReplayControl` ペインは現状 `saved-state.json` に保存されないため、再起動後はもう一度配置する必要がある

### Python helper から

```python
with ReplaySession() as s:
    s.load(...)
    # 別 thread から速度変更
    s.set_speed(10)
```

CLI 起動中の helper には `Ctrl-C` で停止のみ可能。実行中の速度変更は Python コードから `set_speed()` を呼ぶ経路に集約しています。

## REPLAY 中の注文

REPLAY では実口座には送られず、**仮想注文**として処理されます。

特徴:

- `venue="replay"` の注文として live 注文と分離される
- 注文履歴は `tachibana_orders_replay.jsonl` に分かれて記録される
- 買付余力は実口座ではなく、REPLAY ポートフォリオから計算される

注意:

- REPLAY 注文一覧では **取消 / 訂正はできません**
- live の立花注文 API と同じ扱いにはならないため、検証用と割り切るのが基本です

外部から仮想注文を投入したい場合は `ReplaySession.submit_order(...)` を使います。

## live との違い

| 項目 | live | replay |
|---|---|---|
| 起動 | `--mode live` | `--mode replay` |
| 目的 | 監視・実運用 | 検証・練習 |
| 注文 | 実口座 | 仮想 |
| 買付余力 | 実データ | 仮想ポートフォリオ |
| データ供給 | ストリーム購読 | 明示ロード（GUI フォーム / Python helper） |

## どう使うと強いか

### 裁量の振り返り

- 再生対象を 1 銘柄に絞る
- Kline と Time & Sales を並べる
- 必要に応じて仮想注文を入れる

### パターンの反復練習

- 同じ条件の銘柄を複数ロードする
- 比較よりも「1 銘柄を何回も回す」構成にすると判断癖が見えやすい

### 外部スクリプト連携

Python helper の主要 API：

- `ReplaySession.load(...)`
- `ReplaySession.run(strategy_file=..., on_event=...)`
- `ReplaySession.set_speed(...)`
- `ReplaySession.submit_order(...)`
- `ReplaySession.portfolio` / `ReplaySession.status`

GUI を触らずに検証フローを回したい場合の中心はこの 5 本です。

Python スクリプトで一連の操作を自動化する方法は [バックテスト](backtest) を参照してください。
