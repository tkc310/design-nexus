# T09. ディザ／ASCII／シェーダーのテクスチャ

[索引](../index.md) · [2026-10 のスナップショット](../monthly/2026-10.md) · [2026-11 のスナップショット](../monthly/2026-11.md)

- **ID**: T09
- **タグ**: #visual #expression
- **概要**: ディザリング、ASCII アート、ハーフトーン、シェーダーのグラデーション、グレイン（粒子感）で、フラットな画面に質感と個性を足す表現。
- **特徴・適用方法**: 背景やヒーローにシェーダーを敷く（Paper Shaders など）。画像をディザ化する。ASCII アニメーションを使う。グレインのある背景にする。2026-12-01 に確認したヘルプは、シェーダーを code layers に残せる、と書く。条件は Chrome と、`chrome://flags/#canvas-draw-element`。デスクトップアプリと、他の Chromium ブラウザでは非対応、とヘルプは書く。4K（4096px）と一般提供は、2026-12-01 に開いたリリースノートの 11 月分（11-10、11-12、11-17、11-18、11-19、11-20、11-23、11-30）には行が無かった。公式の @figma 投稿（11-03）の入力メモと、転載サイトがそう書いている。投稿本文は開いていない。転載だけでは確度を上げない。
- **向く場面**: 開発者向けツール、AI プロダクト、クリエイティブ系の LP、ポートフォリオ。
- **避ける場面**: 可読性が最優先の業務画面。低スペック端末（GPU 負荷が高い）。
- **代表例**: paper-design/shaders、Ascii Magic MCP
- **ソース**:
  - [X: @basit_designs 2026-08-14「custom Dither + ASCII vibe」](https://x.com/basit_designs/status/2088268079935688847) L50
  - [X: @kail_designs 2026-10-08](https://x.com/kail_designs/status/2108135428767596922) L55 / V3,566 / RT4 / BM90（2026-11-01 10:07 JST）
  - [X: @basit_designs 2026-10-11、グラデーションと liquid glass シェーダー](https://x.com/basit_designs/status/2109288607655829623) L312 / V9,908 / RT12 / BM221（2026-11-01 10:07 JST）。素材の組み合わせ例。Liquid Glass 側は [T10](T10-liquid-glass.md)。
  - [X: Ascii Magic MCP、2026-10-06](https://x.com/kail_designs/status/2107408508450939122) L96
  - [X: グラデーション、グラス、グレイン背景の素材、2026-08-16](https://x.com/ImranUxi/status/2088951277782970449) L1,212 / V61,331
  - [X: @figma 2026-11-03](https://x.com/figma/status/2117306375411818949) L239 / V23,571 / RT22 / BM71（2026-12-01 10:08 JST 頃）。入力のメモは、Shader Town の 4K 書き出しと Code Layers への書き出し、と要約する。本文は開いていない。
  - [シェーダーのヘルプ](https://help.figma.com/hc/en-us/articles/41175721167767-Find-and-use-shaders)
  - [Code layers のヘルプ（シェーダーの条件）](https://help.figma.com/hc/en-us/articles/44193259600535-Code-layers-in-Figma-Design)
  - [X: @BenjaminUIX 2026-11-21](https://x.com/BenjaminUIX/status/2124126065870385636) L899 / V34,497 / RT88 / BM1,307（2026-12-01 10:08 JST 頃）。シェーダー系のツール 8 個、というリンク集。各ツールの中身は本文から確認できない、と入力のメモは言う。
  - [X: @DODOREACH 2026-11-13](https://x.com/DODOREACH/status/2121219331681890314) L19 / V1,229 / RT1 / BM10（2026-12-01 10:08 JST 頃）。コーディングアプリの UI にディザと ASCII が乗った、という観察。反応は小さい。
- **トレンド時期**: 2026-08〜11
- **確度**: 中

- **状態**: steady

## 更新履歴

- 2026-10: 初収録。期間は 2026-08〜10 だが急拡散とは書いていないので、状態は steady。確度は中。
- 2026-10（記録 2026-11-01）: @kail_designs の前の値は 2026-10-31 12:45 JST 頃の L55。いいねは同じ。シェーダーの作例を 1 件追加。ディザ単体の高反応投稿は、この追記の検索では見つかっていない。状態は steady のまま、確度は中のまま。
- 2026-11（記録 2026-12-01）: code layers への条件はヘルプで確認した。4K と一般提供はリリースノートでは確認できず、確度は上げない。状態は steady のまま、確度は中のまま。
