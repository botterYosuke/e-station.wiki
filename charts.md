# Charts

e-station の強みは、**ローソク足だけで終わらず、板・約定・相対比較まで 1 つの作業面に並べられること**です。  
ここでは各ペインを「どんな問いに答えるか」で整理します。

## 早見表

| ペイン | 見るもの | 使いどころ |
|---|---|---|
| **Kline Chart** | OHLCV | まず方向感をつかむ |
| **Heatmap Chart** | 板厚と約定の時系列 | 流動性の偏り、吸収、逃げ |
| **Footprint Chart** | 価格帯ごとの売買内訳 | どこで叩かれたか、受け止められたか |
| **Time & Sales** | 約定リスト | テンポと成行フロー |
| **DOM / Ladder** | 現在の板 | 目先の気配と厚み |
| **Comparison Chart** | 相対変化率 | セクター比較、強弱比較 |

## Kline Chart

- 標準のローソク足ペイン
- 時間足を切り替えながら、全体の文脈をつかむ主力ビュー
- 他のペインを読む前提となる「今どこを見ているか」を合わせる役に向く

向いている使い方:

- Heatmap や Footprint で見えた局所反応を、少し広い時間軸で意味づけする
- 日本株 live 監視の基準面として使う
- replay で自動生成される主ビューとして使う

## Heatmap Chart

![Heatmap DOM](assets/heatmap.png)

Flowsurface 系の核になるビューです。  
**価格 × 時間** のグリッド上に、板の厚みと約定の反応を重ねて読みます。

見るポイント:

- 厚い板がずっと残るのか、直前で逃げるのか
- 約定がぶつかっても価格が進まないか
- どの価格帯に流動性が集まりやすいか

向いている使い方:

- ブレイク前後の「見せ板 / 本気板」を見分けたいとき
- 価格だけでは見えない吸収や拒否を確認したいとき

> Heatmap / DOM 系は **live モードで真価が出る** ペインです。REPLAY では主役は Candle / Trades 側に寄ります。

## Footprint Chart

<p align="center">
  <img src="assets/flowsurface-footprint.png" alt="footprint chart" width="100%" />
</p>

- 1 本のバーの中を、価格帯ごとの売買内訳で見るペイン
- 「上がった / 下がった」だけでなく、**どこで誰が強かったか** を把握しやすい

向いている使い方:

- 上昇したのに買いが続かない場面を見つける
- 戻り売り・押し目買いがどの価格帯で機能したかを観察する

Kline が「結果」、Heatmap が「板の準備」、Footprint は「約定の中身」を見るイメージです。

## Time & Sales

<p align="center">
  <img src="assets/flowsurface-trades-tape.png" alt="time and sales" width="100%" />
</p>

- 約定を流し見するためのリストビュー
- 連続約定、大口、買い売りの偏り、テンポの変化がわかりやすい

向いている使い方:

- Heatmap の反応が実際のフローに裏打ちされているか確認する
- replay で相場のリズムを体感する

## DOM / Ladder

<p align="center">
  <img src="assets/flowsurface-dom.png" alt="dom ladder" width="100%" />
</p>

- 現在の板を価格ごとに積み上げて見るビュー
- 発注や短期判断に近い位置の情報を扱う

向いている使い方:

- 目先のスプレッドや板の厚みを確認する
- 立花証券 live で国内株の気配を見ながら判断する

Heatmap が「履歴つきの板」、DOM/Ladder が「いまこの瞬間の板」と考えると整理しやすいです。

## Comparison Chart

<p align="center">
  <img src="assets/flowsurface-screener.png" alt="comparison and screener" width="100%" />
</p>

- 複数銘柄を変化率ベースで正規化して比較するペイン
- 単体チャートではなく、**どれが相対的に強いか / 弱いか** を見る用途に向く

向いている使い方:

- 同業種や関連銘柄の中で先導株を探す
- 指数と個別株、主力株と周辺株を並べて強弱を見る

## どう組み合わせると強いか

### 1. 方向感 + 板 + フロー

- `Kline Chart`
- `Heatmap Chart`
- `Time & Sales`

最も e-station らしい基本セットです。

### 2. 方向感 + 約定の中身

- `Kline Chart`
- `Footprint Chart`

「上がった / 下がった」の理由を掘りたいときに向きます。

### 3. 発注寄り

- `Kline Chart`
- `DOM/Ladder`
- `Order Entry`
- `Order List`

国内株 live の執行寄りセットです。
