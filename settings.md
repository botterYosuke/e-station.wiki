# Settings

e-station の設定は、見た目だけでなく **作業面の保存** と **接続まわり** に強く関わります。

## できること

サイドバーの設定パネルから直接操作できる項目は次のとおりです。

| 項目 | UI ラベル | 内容 |
|---|---|---|
| **テーマ** | `Theme` | 配色テーマの切替 |
| **テーマ編集** | `Theme editor` | カスタムテーマの編集 |
| **ネットワーク** | `Network` | プロキシ設定 |
| **タイムゾーン** | `Time zone` | UTC / Local の切替 |
| **サイドバー位置** | `Sidebar position` | 左 / 右の切替 |
| **UI スケール** | `Interface scale` | `+` / `-` で表示倍率変更 |
| **Binance 約定取得** | `Fetch trades (Binance)` | Binance ヒストリカル trade 取得の ON/OFF |
| **データ保存先** | `Open data folder` | state / cache / WAL の配置確認 |

レイアウトとサウンドはサイドバー全体（レイアウトピッカー / 音量スライダー）から操作します。

## レイアウト

e-station は、**レイアウト資産を作って使い回す** ことで真価が出ます。

<p align="center">
  <img src="assets/flowsurface-panes.png" alt="layout example" width="100%" />
</p>

おすすめの分け方:

- 国内株 live 用
- オーダーフロー観測用
- replay 検証用
- サブモニタ用ポップアウト構成

保存対象には、ペインの種類だけでなく、ポップアウト状態も含まれます。

## テーマと視認性

Flowsurface 系 UI を土台にしているため、暗色ベースの観測面と相性が良いですが、e-station 側では以下を調整できます。

<p align="center">
  <img src="assets/flowsurface-customizability.png" alt="customizability and themes" width="100%" />
</p>

- テーマ切替
- 独自テーマ編集
- UI スケール
- サイドバー位置

長時間使う前提なら、まず **文字サイズ / スケール / 背景コントラスト** を詰めるのがおすすめです。

## データ保存先

設定画面から **Open data folder** を開けます。  
このフォルダには、状態保存や注文監査ログなどが集まります。

代表例:

- 保存済みレイアウト / 状態
- live 注文の WAL
- replay 注文の WAL
- キャッシュ類

## replay モードでの保存挙動

replay 起動中は **`saved-state.json` を読みも書きもしません**。これにより:

- 起動時は常にデフォルト状態（空ペイングリッド）から始まる
- 終了時に live モードの設定・ウィンドウ配置を上書きしない
- `ReplayControl` ペインも現状は永続化対象外（再起動すると消える）

「replay で配置したペインが live に持ち越せない / 戻れない」のはこの仕様によるものです。

## Tachibana / live 接続

live で立花証券を使う場合は、アプリ本体だけでなく Python 側エンジンの状態も関わります。

把握しておくとよい点:

- 立花証券のログイン状態は venue の準備完了に直結する
- セッション切れ時は再ログイン導線が必要になる
- live と replay はモードをまたいで共有しない

## 外部連携 / 自動化

Phase 8 でローカル HTTP API（ポート 9876）は完全廃止され、外部連携の入口は **Python helper（`engine.replay_session`）** に一本化されました。

代表的な用途:

- replay データ投入: `ReplaySession.load(...)`
- replay 戦略実行: `ReplaySession.run(strategy_file=..., on_event=...)`
- replay 速度変更: `ReplaySession.set_speed(...)`
- 仮想注文の投入: `ReplaySession.submit_order(...)`
- portfolio / status snapshot: `ReplaySession.portfolio` / `.status`
- live ログイン（テスト用途）: `LiveSession.login()`

GUI が起動済みなら helper は **attach mode** で接続して event stream を共有し、GUI なしなら **in-process mode** で完結します。CLI 入口は `python -m engine.replay_session run ...`。

## 設定を詰める順番

1. UI スケール
2. テーマ
3. サイドバー位置
4. ベースレイアウト作成
5. ポップアウト整理
6. API / 外部連携

最初から細部をいじるより、**まず 2〜3 個の定番レイアウトを作る** ほうが運用しやすくなります。
