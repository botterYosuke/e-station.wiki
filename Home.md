---
title: 操作ガイド
---

# e-station 操作ガイド

![e-station screenshot](assets/screenshot.png)

**e-station** は Rust 製のデスクトップ・マーケットチャートアプリです。
[flowsurface](https://flowsurface.com/) をベースに、**国内株式（立花証券 e支店）**
**過去データのリプレイ**・**仮想売買 / PnL 管理** を加えた拡張版です。

複数のチャートペインを 1 画面に並べ、ローソク足・板ヒートマップ・フットプリント・
歩み値・DOM をリアルタイムに同時表示できます。

---

## ✨ 何ができる？（パッと見ガイド）

| やりたいこと | 使う機能 | 詳細 |
|---|---|---|
| 🕯 リアルタイムにローソク足を見る | **Kline Chart** | [チャート](charts#kline-chart) |
| 🌡 板の厚みと約定の流れを可視化する | **Heatmap Chart** | [チャート](charts#heatmap-chart) |
| 📊 価格帯ごとの売買バランスを見る | **Footprint Chart** | [チャート](charts#footprint-chart) |
| 💸 約定をリアルタイムで流し読みする | **Time & Sales** | [チャート](charts#time--sales) |
| 📚 板情報（L2 Depth）を見る | **DOM / Ladder** | [チャート](charts#dom--ladder) |
| 🆚 複数銘柄の値動きを比較する | **Comparison Chart** | [チャート](charts#comparison-chart) |
| ⏪ 過去の相場を再生して練習する | **REPLAY モード** | [リプレイ](replay) |
| 🧪 仮想注文で PnL シミュレーションする | **REPLAY 仮想取引** | [リプレイ](replay#仮想取引replay-モード中) |
| 🇯🇵 国内株を立花証券から発注する | **Order Entry** | [注文](orders) |
| 🪟 別モニタにペインを切り出す | **ポップアウトウィンドウ** | [設定](settings#ポップアウトウィンドウ) |
| 🤖 外部ツールから操作する | **HTTP API** | [設定](settings#http-api外部制御) |

---

## 🌡 板ヒートマップでマーケット構造を見る

![Heatmap DOM](assets/heatmap.png)

価格 × 時間のグリッドに、板の厚み（bid/ask 流動性）と約定ボリュームを
重ねて表示します。価格グルーピングは表示倍率に合わせて自動で調整され、
オプションでボリュームプロファイルも重ねられます。

→ [Heatmap Chart の詳細](charts#heatmap-chart)

---

## 📐 マルチペイン・レイアウト

ペインを縦横に分割し、同じ銘柄を異なる切り口（足種・チャート種類）で
並べたり、複数銘柄を並べてリンクグループ（A〜I）で一括銘柄切替できます。

レイアウトは保存・切替可能で、別ウィンドウへのポップアウトにも対応します。

→ [基本的な使い方 — ペイン操作](getting-started#ペイン操作)

---

## 🏛 対応取引所

| 取引所 | チャート | 板・歩み値 | リプレイ | 注文 |
|--------|:---:|:---:|:---:|:---:|
| Binance Spot / Linear / Inverse | ✅ 全 tf | ✅ | ✅ 完全 | — |
| Bybit | ✅ 全 tf | ✅ | ⚠️ kline のみ | — |
| Hyperliquid | ✅ 全 tf | ✅ | ⚠️ kline のみ | — |
| OKX | ✅ 全 tf | ✅ | ⚠️ kline のみ | — |
| MEXC | ✅ 全 tf | ✅ | ⚠️ kline のみ | — |
| 立花証券 e支店 | ✅ 日足のみ | ✅ | ⚠️ 日足のみ | ✅ |

---

## 📖 目次（深掘り）

1. [基本的な使い方](getting-started) — 起動・画面構成・ペイン分割・銘柄切替・ヘッダーバー
2. [チャート](charts) — 6 種のペインタイプとそれぞれの設定
3. [リプレイ](replay) — 過去再生・速度切替・仮想取引・HTTP API
4. [注文（立花証券）](orders) — Order Entry / Order List / Buying Power
5. [設定・カスタマイズ](settings) — テーマ・タイムゾーン・レイアウト保存・HTTP API

---

## 🔗 関連リンク

- フォーク元: [flowsurface.com](https://flowsurface.com/) / [GitHub](https://github.com/akenshaw/flowsurface)
- e-station リポジトリ: [github.com/botterYosuke/e-station](https://github.com/botterYosuke/e-station)
- エンジニア向け実装仕様書: [docs/](https://botteryosuke.github.io/e-station/)
