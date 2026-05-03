# Replay

e-station の REPLAY は、単なるチャート再生ではなく、**NautilusTrader ベースの再生エンジン**と **デスクトップ UI** をつないだ検証モードです。

## 最初に押さえること

- REPLAY は **`--mode replay` で起動**する
- データ投入は **GUI メニュー `File > Replay を開始...` のフォーム**、もしくは **`python -m engine.replay_session run ...`** から行う
- 読み込み後、Candle / Time & Sales / REPLAY 注文一覧 / REPLAY 買付余力が自動生成される
- 速度は `ReplayControl` ペイン、または Python helper の `ReplaySession.set_speed(...)` で切り替える
- 戦略ファイル（`.py`）は **GUI フォームの `strategy_file` 欄**、もしくは CLI の `--strategy` で必須指定する
- 同時に扱える銘柄は **最大 4 件**（`MAX_REPLAY_INSTRUMENTS = 4`）
- `ReplayControl` ペインは現時点で **永続化されない**（再起動すると消える）
- replay モードは `saved-state.json` を **読みも書きもしない**（live のレイアウトを汚さない）

> Phase 8 でローカル HTTP API（ポート 9876）は完全廃止されました。`curl POST /api/replay/...` 経由の起動経路は使えません。代わりに GUI フォームか Python helper を使ってください。

## 起動

```bash
cargo run -- --mode replay
```

## データの読み込み

### A. GUI から（最短）

1. `cargo run -- --mode replay` で起動する（GUI が空ペイン状態で待機）
2. `File > Replay を開始...` を選ぶ
3. 表示されるダイアログに次を入力する
   - `instrument_id` 例: `7203.TSE`
   - `start_date` / `end_date` 例: `2024-01-01` / `2024-03-31`
   - `granularity` `Daily` / `Minute` / `Trade`
   - `strategy_file` `.py` を選択
   - `initial_cash` 例: `1000000`
4. `[開始]` を押すと REPLAY 用ペインが自動生成され、tick が流れ始める

### B. Python helper / CLI から

GUI を起動しなくても Python だけで完結します。GUI が起動済みなら helper は **attach mode** で接続し、GUI のチャートも同時に動きます。

```bash
uv run python -m engine.replay_session run \
    --strategy docs/example/buy_and_hold.py \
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
        strategy_file="docs/example/buy_and_hold.py",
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
- サンプルは [`docs/example/`](../../example/) にあります（`buy_and_hold.py`）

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

Python スクリプトで一連の操作を自動化する方法は [バックテスト](backtest.md) を参照してください。
