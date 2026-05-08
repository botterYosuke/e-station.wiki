# Getting Started

![e-station overview](assets/screenshot.png)

このページは、**最短で e-station の操作感をつかむための入口**です。  
先に 1 点だけ押さえると、e-station は現在 **起動時に `live` か `replay` を選ぶ設計**です。

## 導入前チェックリスト

| 用途 | 必要なもの |
|---|---|
| **すべての起動** | `--mode live` または `--mode replay` のいずれかを必ず指定（省略すると即終了） |
| **外部エンジンに attach** | `FLOWSURFACE_ENGINE_TOKEN` を Python 側 `--token` と一致させる |
| **立花証券 dev 自動ログイン**（debug ビルドのみ） | `.env` に `DEV_TACHIBANA_USER_ID` / `DEV_TACHIBANA_PASSWORD` / `DEV_TACHIBANA_DEMO=true` |
| **本番 URL への発注** | `TACHIBANA_ALLOW_PROD=1`（未設定なら HTTP 送信は遮断される） |
| **replay** | `S:/j-quants/` 配下に J-Quants 月次 CSV.gz（`JQUANTS_DIR` で上書き可） |
| **replay を CLI から駆動** | `uv run python -m engine.replay_session run --strategy <.py> --instrument <id> --start <date> --end <date>` |

`.env` のひな形は [.env.example](https://github.com/botterYosuke/e-station/blob/main/.env.example) を参照してください。release ビルドでは安全装置として `DEV_TACHIBANA_*` の自動ログイン fast path は **無効**です。

## 起動パターン

### live モード

```bash
cargo run -- --mode live
```

- 取引所や立花証券のリアルタイムデータを見るモード
- Heatmap / DOM / Ladder のような **Depth 系ペイン**は基本こちら
- 立花証券を使う場合は、別途ログイン状態が必要

### replay モード

```bash
cargo run -- --mode replay
```

- 過去データの再生と仮想注文を行うモード
- 起動後に GUI メニュー `File > Replay を開始...` のフォームで銘柄・期間・戦略ファイルを指定する
- 外部スクリプトから動かす場合は `python -m engine.replay_session run ...`（GUI 起動済みなら自動で attach し、チャートも同時に動く）
- 読み込み成功後、REPLAY 用のペインが自動生成される

## 画面の見取り図

| エリア | 役割 |
|---|---|
| **左サイドバー** | 銘柄検索、注文、レイアウト、音量、設定 |
| **中央ペイングリッド** | チャートやパネルを縦横分割して並べる主領域 |
| **ポップアウトウィンドウ** | 個別ペインを別モニタへ切り出す |
| **各ペインのヘッダ** | 銘柄、時間足、リンクグループ、個別設定 |

<p align="center">
  <img src="assets/flowsurface-panes.png" alt="multi-pane starter layout" width="100%" />
</p>

## 最初の 10 分

### 1. live で観測面を作る

1. `cargo run -- --mode live` で起動
2. 左の検索から銘柄を選ぶ
3. 最初のペインを `Kline Chart` にする
4. もう 1 つペインを分割し、`Heatmap Chart` か `DOM/Ladder` を置く
5. 両方を同じリンクグループに入れて、銘柄同期を試す

### 2. replay で検証面を作る

1. `cargo run -- --mode replay` で起動
2. `File > Replay を開始...` メニューで銘柄・期間・戦略ファイル・初期資金を指定して開始
3. 自動生成された Candle / Time & Sales / REPLAY 注文一覧を確認
4. 必要なら `ReplayControl` ペインで速度を `1x / 10x / 100x` に切り替える

## ペイン操作

### 分割

- フォーカス中ペインを基準に上下または左右へ分割
- Starter ペインからコンテンツ種別を選ぶ

### よく使うペイン

| ペイン | 向いている用途 |
|---|---|
| `Kline Chart` | 方向感、日中の推移、基本の相場把握 |
| `Heatmap Chart` | 板の厚みと約定の吸収・逃げを読む |
| `Footprint Chart` | 価格帯別の売買バランスを見る |
| `DOM/Ladder` | 現在の気配を細かく追う |
| `Time & Sales` | 成行の流れとテンポを追う |
| `Comparison Chart` | 複数銘柄の相対変化を見る |
| `Order List` / `Buying Power` | live 注文や replay 仮想口座の確認 |

### リンクグループ

- 複数ペインに同じグループ名を付けると、銘柄切替を同期できる
- 例: `Kline + Heatmap + DOM` を 1 セットとしてまとめる

### ポップアウト

- ペインを別ウィンドウに切り出して、サブモニタへ逃がせる
- レイアウト保存の対象にもなる

## live と replay で違うこと

| 項目 | live | replay |
|---|---|---|
| 起動 | `--mode live` | `--mode replay` |
| 板データ | 使える | 基本使わない / Depth 系は主役ではない |
| 注文 | 立花証券 live 注文 | 仮想注文 |
| 買付余力 | 実口座ベース | 仮想ポートフォリオベース |
| データ投入 | 自動購読 | GUI フォーム or `python -m engine.replay_session run` で明示投入 |

## 迷ったときのおすすめ構成

### 国内株 live

- 左: 検索
- 中央上: `Kline Chart`
- 中央下: `DOM/Ladder`
- 右: `Order Entry` または `Order List`

### オーダーフロー観測

- 左: 銘柄リスト
- 中央左: `Heatmap Chart`
- 中央右上: `Footprint Chart`
- 中央右下: `Time & Sales`

<p align="center">
  <img src="assets/flowsurface-footprint.png" alt="footprint example" width="100%" />
</p>

### replay 検証

- 中央上: 自動生成された `Kline Chart`
- 中央下: 自動生成された `Time & Sales`
- 別ペイン: `ReplayControl`
- 補助: `Order List (REPLAY)` / `Buying Power (REPLAY)`

---

## プラットフォームごとの注意

### Linux

Linux ではメニューバーが OS ネイティブ（GTK）ではなく、**アプリ内ウィジェットとして描画**されます。タイトルバー直下にメニューバーが表示されます。メニュー項目・キーボードショートカットの動作は Windows / macOS と変わりません。

### macOS

`Cmd+Q` は OS が処理するため、未保存変更の確認ダイアログが出ずにそのまま終了します（既知の制約）。終了前に `Cmd+S` で保存してください。
