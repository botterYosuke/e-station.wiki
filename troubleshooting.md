# Troubleshooting

「設定したはずなのに動かない」「ログにこのメッセージが出る」を起点に逆引きできるページです。  
ログの場所は **release** ビルドが `~/AppData/Roaming/flowsurface/flowsurface-current.log`、**debug** ビルドはターミナル stdout です。

## 起動できない

### `flowsurface: --mode is required`

`--mode live` または `--mode replay` を必ず付けてください。N1.13 以降、省略起動は即終了する仕様です。

```bash
cargo run -- --mode live
cargo run -- --mode replay
```

VSCode から起動する場合は `.vscode/launch.json` の `Rust: Debug (CodeLLDB) - live` / `... - replay` のいずれかを選びます。

### `error: data engine connection failed to initialise`

`--data-engine-url` を指定してアプリ側に attach させるとき、Rust 側 env var `FLOWSURFACE_ENGINE_TOKEN` と Python `--token` が一致していないとここで落ちます。

```bash
# Python
uv run python -m engine --port 19876 --token dev-token

# Rust
FLOWSURFACE_ENGINE_TOKEN=dev-token cargo run -- --mode live --data-engine-url ws://127.0.0.1:19876/
```

`SCHEMA_MAJOR` の不一致でも同じエラーになります。`engine-client/src/lib.rs` と `python/engine/schemas.py` の両定数を確認してください。

### `engine ws read error` / 接続が頻繁に切れる

Python サーバーの `websockets.serve` で `compression=None` を指定する必要があります。permessage-deflate 圧縮が有効のままだと fastwebsockets 側で RSV1 フレームを拒否して切断します（既知の落とし穴）。

## 立花証券まわり

### dev 自動ログインが効かない

`DEV_TACHIBANA_*` env var を `.env` に書いても、次の場合は無効化されます。

| 状況 | 必要なもの |
|---|---|
| `cargo run --release`（release ビルド） | **無効化される**（安全装置）。debug ビルドで起動する |
| `uv run python -m engine ...` 手動起動 | `FLOWSURFACE_DEV_TACHIBANA_LOGIN_ALLOWED=1` も必要 |
| 旧 env 名（`DEV_USER_ID` 等）を使っている | `DEV_TACHIBANA_*` 形式のみ有効 |

### 本番 URL に送信できない / `ValueError: prod URL blocked`

`guard_prod_url()` が本番 URL への HTTP 送信を遮断しています。本番に出すときだけ:

```bash
TACHIBANA_ALLOW_PROD=1 cargo run --release -- --mode live
```

デモ URL（`demo-kabuka.e-shiten.jp`）は対象外なのでこの env は不要です。

### EVENT WebSocket / 板情報が届かない

Rust にログを足す前に、まず実機診断スクリプトで切り分けます。

```bash
uv run python scripts/diagnose_tachibana_ws.py --ticker 6758 --frames 5
uv run python scripts/smoke_tachibana_login.py
```

REST snapshot → WS 接続 → KP/FD フレーム受信のどこで切れているかを 5 ステップで出力します。

## 注文

### HTTP 注文 API が応答しない / `connection refused` on port 9876

Phase 8 でローカル HTTP API（`POST /api/order/...` / `POST /api/replay/...`）は完全廃止されました。発注は GUI の Order Entry ペイン、もしくは Python `LiveSession` 経由に移行してください。詳細は [Orders](orders.md) を参照。

## Replay

### `Replay を開始...` で `strategy_file` を空のまま開始した

GUI フォームの `strategy_file` は必須項目です。空のままだとフォーム側で弾かれます。CLI（`python -m engine.replay_session run`）でも `--strategy` の指定が必須です。

### `Subscribe: unknown venue 'replay'` がログに出る

Python は replay を実 venue として登録しないため、`Subscribe` / `FetchKlines` は仕様上拒否されます。チャートの初期履歴は出ず、streaming で push される `KlineUpdate` を受信して 1 本ずつ積まれていきます。バグではありません。

### 速度変更は `set_speed()` のみ（pause / resume なし）

`ReplaySession.set_speed(multiplier)` で速度切替のみサポート。`pause` / `resume` 相当は未実装です。停止したい場合は `ReplaySession.stop()`（または `Ctrl-C`）で run() を抜けてください。

### 速度キャップ

`SLEEP_CAP_SEC=0.200` により tick 間隔は最大 200ms にキャップされます。1x でも実時間と一致しないことがあります。

### `ReplayControl` ペインが再起動で消える

仕様です。replay モードは `saved-state.json` を読み書きせず、`ReplayControl` 自体も永続化対象外です。

### 5 銘柄目をロードできない

`MAX_REPLAY_INSTRUMENTS = 4`。同時に扱える銘柄は 4 件までです。

### `EngineBusy` event を受信した

engine 内 state machine（ReplayState / LiveState）が遷移を拒否したサインです。例えば `Loaded` 中にもう一度 `LoadReplayData` を投げると `EngineBusy` が返ります。GUI と Python helper を同時に発火させた場合は **first-come-first-served**。helper 側では `BusyError` 例外として surfacing します。

## UI 全般

### 前回のレイアウトに戻れない / 起動するたびに違う

- replay モードは `saved-state.json` を読み書きしないため、毎回デフォルトレイアウトです
- live モードでも `%APPDATA%\flowsurface\saved-state.json` を消すとリセットされます

### 注文 WAL の場所を変えたら重複発注ガードが効かなくなった

`tachibana_orders.jsonl` のパスは `data_path` に依存します。パスを変えると別の WAL を参照するため、重複発注防止が効きません。設定を変えないでください。

## それでも直らないとき

1. ログを確認（release は `flowsurface-current.log`、debug は stdout）
2. `bash tests/e2e/smoke.sh` でハンドシェイク・接続安定性を確認
3. 過去の見逃しパターンを `.claude/skills/bug-postmortem/MISSES.md` で検索
