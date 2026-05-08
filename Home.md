# e-station Wiki

<p align="center">
  <img src="assets/hero.avif" alt="e-station hero" width="100%" />
</p>

**e-station** は、[Flowsurface](https://flowsurface.com/) のマイクロストラクチャ分析体験を土台に、**日本株（立花証券 e支店）** と **NautilusTrader ベースの REPLAY / 仮想売買** を統合したデスクトップ型トレーディングワークステーションです。

GitHub の README だけでは拾いにくい「何ができるか」「どのモードで何が違うか」「どこから触り始めるべきか」を、この Wiki で整理しています。

> **このリポジトリのドキュメントは 2 系統に分かれています。**
> - **公開 MkDocs サイト** ([docs/](https://botteryosuke.github.io/e-station)): 開発者向けの設計仕様・アーキテクチャ
> - **この Wiki** ([docs/wiki/](https://github.com/botterYosuke/e-station/wiki)): エンドユーザー向けの操作・運用マニュアル
>
> 「使い方を知りたい」ならこの Wiki、「実装の中身を知りたい」なら MkDocs サイトを参照してください。

## このアプリの芯

- **見る**: ローソク足だけでなく、Heatmap / DOM / Footprint / Time & Sales まで同じ画面で扱える
- **切り替える**: マルチペインとリンクグループで、複数銘柄・複数視点を素早く往復できる
- **試す**: REPLAY モードでは過去データの再生と仮想注文を同じ UI で回せる
- **つなぐ**: Rust UI と Python エンジンが分離されており、Python helper（`ReplaySession` / `LiveSession`）から自動化もしやすい

## e-station の立ち位置

競合ツールをざっくり並べると、e-station は次の中間にいます。

| 系統 | 強み | e-station との関係 |
|---|---|---|
| **TradeStation / NautilusTrader** | 高度な分析・戦略・自動売買 | e-station は裁量 UI を厚くしつつ、REPLAY 側で NautilusTrader を活用 |
| **HYPER SBI 2 / マネックストレーダー / kabuステーション / ネットストック・ハイスピード / MARKETSPEED** | 国内株の発注・銘柄監視・ブローカー密着 UX | e-station は国内株注文を取り込みつつ、板ヒートマップやマルチペイン観測を前面に出す |
| **Flowsurface** | オーダーフロー可視化、ヒートマップ、軽量な Rust デスクトップ | e-station の UX と視覚言語のベース。そこに日本株・REPLAY・注文機能を拡張 |

言い換えると、**「国内株も扱える Flowsurface 系の観測 UI」** と **「裁量トレードに寄せた軽量フロントエンド付き Nautilus 系 REPLAY 環境」** の両方を狙っているのが e-station です。

## まず知っておきたい 2 モード

e-station は **`--mode live`** または **`--mode replay`** で起動し、起動後はウィンドウ下部のステータスバーから live ↔ replay をいつでも切り替えられます。

| モード | 目的 | 主な特徴 |
|---|---|---|
| **`--mode live`** | リアルタイム監視・立花証券での実運用 | 取引所 / 立花証券のストリームを購読。Depth 系ペインが使える |
| **`--mode replay`** | 過去データ再生・検証・仮想売買 | メニューバー上の Replay コントロールバーまたは `python -m engine.replay_session run ...` でデータ投入。REPLAY 用の注文一覧・買付余力ペインが自動生成される |

ステータスバーの **`● LIVE` / `● REPLAY` バッジをクリック**（または `Ctrl/Cmd+M`）でモードを切り替えられます。切替時は engine が再起動します。

## 画面の印象

<p align="center">
  <img src="assets/screenshot.png" alt="e-station multi-pane workspace" width="100%" />
</p>

e-station の見せ場は、1 枚のチャートではなく **複数の観測面を同時に並べること** にあります。  
ローソク足、ヒートマップ、フットプリント、DOM、歩み値を別々のアプリで切り替えるのではなく、ひとつの作業面に固定できるのが強みです。

## 代表 UI

<p align="center">
  <img src="assets/flowsurface-panes.png" alt="multi-pane layouts" width="100%" />
</p>

![Heatmap view](assets/heatmap.png)

Flowsurface 由来の強みは、単なるローソク足表示ではなく、**板の厚み・約定の偏り・価格帯ごとの反応**を 1 画面の中で読めることです。  
そのうえで e-station は、国内株や REPLAY にも同じ「観測の型」を持ち込もうとしています。

## 何が他と違うのか

<p align="center">
  <img src="assets/flowsurface-og.png" alt="flowsurface style overview" width="100%" />
</p>

ブローカー系ツールが強いのは、注文導線、ランキング、ニュース、銘柄監視です。  
一方 e-station が伸ばしているのは、**板と約定を読むための視覚化**、**レイアウト資産化**、**REPLAY との往復**です。

## 追加で読んでほしいページ

- [Modes & Venues](https://github.com/botterYosuke/e-station/wiki/modes-and-venues)  
  live / replay の違いと、どの市場で何が使えるかを 1 枚で把握できます。
- [ライブ戦略実行](https://github.com/botterYosuke/e-station/wiki/live-strategy)  
  REPLAY で検証した戦略を、そのまま立花証券の本番ストリームで動かす方法。

## 何から読めばいい？

1. [Getting Started](https://github.com/botterYosuke/e-station/wiki/getting-started)  
   起動方法、`live / replay` の違い、最初の 10 分で触るべき操作。
2. [Modes & Venues](https://github.com/botterYosuke/e-station/wiki/modes-and-venues)  
   live / replay、国内株 / 暗号資産、Depth / Replay / 注文の対応範囲。GUI からのモード切替。
3. [Charts](https://github.com/botterYosuke/e-station/wiki/charts)  
   Heatmap / Kline / Footprint / DOM / Time & Sales / Comparison の見どころ。
4. [Replay](https://github.com/botterYosuke/e-station/wiki/replay)  
   REPLAY モードの起動、データ投入、速度制御、仮想注文、`SCENARIO` 定数。
5. [バックテスト](https://github.com/botterYosuke/e-station/wiki/backtest)  
   headless 版と Rust UI 版の 2 通りの実行方法、パラメータの変え方、現時点の制約。
6. [ライブ戦略実行](https://github.com/botterYosuke/e-station/wiki/live-strategy)  
   `LiveSession.run()` による戦略の live 実行、`max_qty` / `max_notional_jpy` 安全装置、IPC イベント、GUI 余力パネル連携。
6. [ファイル操作](https://github.com/botterYosuke/e-station/wiki/file-menu)  
   Save / Open / キーボードショートカット / 未保存変更の確認ダイアログ。
7. [Orders](https://github.com/botterYosuke/e-station/wiki/orders)  
   立花証券の live 注文と、REPLAY 注文一覧 / 仮想買付余力の違い。
8. [Settings](https://github.com/botterYosuke/e-station/wiki/settings)  
   レイアウト、テーマ、データ保存先、外部連携、接続まわり。
9. [Troubleshooting](https://github.com/botterYosuke/e-station/wiki/troubleshooting)  
   起動できない / 注文が 503 / replay の挙動が変などを逆引きで解決する。

## 参照元と謝辞

- フォーク元: [Flowsurface](https://flowsurface.com/) / [flowsurface-rs/flowsurface](https://github.com/flowsurface-rs/flowsurface)
- 実装リポジトリ: [botterYosuke/e-station](https://github.com/botterYosuke/e-station)
- REPLAY エンジンの基盤: [NautilusTrader](https://nautilustrader.io/)

この Wiki の画像は、フォーク元 Flowsurface 系のビジュアル資産を活かしつつ、e-station の実装内容に合わせて再構成しています。
