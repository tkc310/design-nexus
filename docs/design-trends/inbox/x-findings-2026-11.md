# X findings 2026-11

- 収集者: Takashi's Grok Bot assistant
- 収集日時: 2026-12-01 10:08 JST（反応数はすべてこの時刻の前後数分に取得）
- 検索の範囲: 2026-11-01 〜 2026-11-30（JST）。公開投稿。X の全期間検索 API（search_posts_all）を start_time=2026-10-31T15:00:00Z、end_time=2026-11-30T15:00:00Z、関連度順、1 クエリ最大 25 件で使用。API にいいね数の絞り込みが無いため min_faves は使っておらず、取得後にいいね数で並べて選んだ。
- クエリ（29 本）: `(UI design OR web design) trend min_faves:200 -is:retweet lang:en`、`"design system" (AI OR agent OR MCP) -is:retweet lang:en`、`"DESIGN.md" -is:retweet`、`Figma (launch OR beta OR "now available" OR Config) -is:retweet lang:en`、`"AI slop" (design OR UI OR website) -is:retweet`、`("vibe design" OR "vibe designing") -is:retweet`、`"motion design" (Claude OR agent OR Remotion OR HTML) -is:retweet`、`(typography OR typeface OR font) "web design" -is:retweet lang:en`、`("liquid glass" OR glassmorphism) -is:retweet lang:en`、`("generative UI" OR "agentic UI" OR "agent UX") -is:retweet`、`(shader OR dither OR ASCII) (website OR design OR UI) -is:retweet lang:en`、`("design engineer" OR "design engineering") -is:retweet lang:en`、`(color palette OR "color trend" OR "Pantone") design -is:retweet lang:en`、`(UIデザイン OR Webデザイン) トレンド -is:retweet lang:ja`、`デザインシステム (AI OR エージェント OR MCP) -is:retweet lang:ja`、`(Figma OR フィグマ) (新機能 OR リリース) -is:retweet lang:ja`、`(Claude OR Codex OR Cursor) (デザイン OR UI) スキル -is:retweet lang:ja`、`(Claude OR "Claude Code") (UI OR frontend) design skill -is:retweet lang:en`、`(Three.js OR WebGL) (website OR site) -is:retweet lang:en`、`("Google Stitch" OR "Figma Make" OR v0 OR Lovable) design -is:retweet lang:en`、`(アニメーション OR モーション) (Webデザイン OR UI) -is:retweet lang:ja`、`from:figma -is:retweet -is:reply`、`Astryx (Meta OR design system) -is:retweet`、`(hallmark OR impeccable) (skill OR design) -is:retweet`、`("hand-drawn" OR handmade OR "human-made") (web design OR UI OR website) -is:retweet lang:en`、`("3D transforms" OR 3D変形) Figma -is:retweet`、`("anti-grid" OR アンチグリッド OR "broken grid") -is:retweet`、`("Google Stitch" OR "Stitch") (DESIGN.md OR design) Google -is:retweet lang:en`、`("taste" ) (AI design OR frontend OR UI) skill -is:retweet lang:en`
- 取得件数: 重複を除いて 682 件。そのうち下の投稿を採用し、反応の大きいものを中心に見送りも記録した。
- 参考に Web で確認したもの（クラウドエージェント側で再確認すること）:
  - Figma 3D transforms（2026-11-12 発表、オープンベータ）: https://help.figma.com/hc/en-us/articles/44568893374999-Use-3D-transform-and-perspective-effects-in-Figma-Design 、https://www.figma.com/blog/how-3d-transforms-and-figmas-agent-brought-a-launch-video-to-life/
  - Figma Code Layers の全員開放（2026-11-04）: https://www.figma.com/blog/workflow-lab-build-with-code-on-the-canvas-using-the-figma-agent-and-code-layers/ 、https://help.figma.com/hc/en-us/articles/44193259600535-Code-layers-in-Figma-Design
  - Meta Astryx: https://github.com/meta/astryx 、https://astryx.atmeta.com/blog/introducing-astryx 、https://astryx.atmeta.com/docs/working-with-ai
  - Hallmark（Together AI、MIT）: https://github.com/nutlope/hallmark
  - 月次トレンド記事（二次資料、確度の根拠にはしない）: https://happypixelslab.com/blog/top-5-website-design-trends-in-december-2026 、https://save.design/web-design-trends-2026 、https://uidiscovery.com/trends

## 収集者のまとめ（参考。判断はクラウドエージェントが Web と突き合わせて行う）

- T01 アンチ AI スロップ: 「AI slop を消すスキル N 個」型の投稿が月内に多数で、表示 30 万級もある。手法がスキル（Hallmark、Impeccable、Taste Skill、Emil Kowalski のスキル、Anthropic frontend-design）として配られる段階。rising 継続の材料。
- T06 エージェントのモーション: 「Opus 5.5 / Fable 5.2 に渡す N 個のリポジトリ」型が月を通して続く。話題量は大きいが宣伝の重複が多く、出自の主張（Netflix）は未確認のまま。
- T02: Meta Astryx（エージェント対応のデザインシステム、AGENTS.md と MCP）と、DESIGN.md を 1000 個集めた投稿。
- T04 / T16 / T07 / T09: Figma 公式の更新（Code Layers 全員開放、Specs の iOS 対応、Figma Motion のスプリングと Lottie、Shader Town の 4K と Code Layers 書き出し）。
- 新規候補 A: Figma の 3D transforms（11/12 オープンベータ）を起点にした、UI デザインでの 3D 変形・パースペクティブ表現。公式投稿の反応が大きく、作例も続いた。T13（WebGL の没入型サイト）とは別物で、ツール内の 2.5D 表現。
- 新規候補 B: 手描き・ハンドクラフト・アンチグリッド（AI の均一さへの反動）。根拠は個人のまとめと願望の投稿、宣伝のリポジトリ一覧で、X の反応は小さい〜中くらい。T01 の派生として扱うか、別 ID にするかは Web の資料次第。
- T15 Generative UI: 実装例と宣伝がある一方、「未来ではない、に移った」という反対の見方もある。

## 投稿

- URL: https://x.com/flxrnc/status/2117318336837017846
- 投稿日時: 2026-11-03 03:10 JST
- 著者: @flxrnc
- いいね: 1649
- 表示: 154062
- リポスト: 168
- ブックマーク: 3523
- メモ: Opus 5.5 に渡す動画生成系リポジトリ 14 個の紹介（HyperFrames、Remotion、GSAP、Blender、FFmpeg）。主張は「コードから動画・3D・字幕まで作れる」。リポジトリ一覧型の宣伝投稿で、各リポジトリの中身は本文から確認できない。
- 関連: T06

- URL: https://x.com/flxrnc/status/2125681086722097551
- 投稿日時: 2026-11-26 05:00 JST
- 著者: @flxrnc
- いいね: 2025
- 表示: 147578
- リポスト: 227
- ブックマーク: 3872
- メモ: 同じ著者の月末の続編。Fable 5.2 / Opus 5.5 向けのアニメーション用リポジトリ 15 個。月内に同型の「N repos」投稿が多数（@woodxbt、@0xsoul、@renproton など）あり、話題量は続いているが宣伝の重複が多い。
- 関連: T06

- URL: https://x.com/dyfwsammy/status/2118615353336922149
- 投稿日時: 2026-11-06 17:03 JST
- 著者: @dyfwsammy
- いいね: 270
- 表示: 17143
- リポスト: 27
- ブックマーク: 317
- メモ: 「Netflix engineers が 20 リポジトリを共有」と主張。10 月と同じ出自の主張で、本文から確認できない（未確認のまま）。
- 関連: T06

- URL: https://x.com/HeLi8866/status/2119324703655674353
- 投稿日時: 2026-11-08 16:02 JST
- 著者: @HeLi8866
- いいね: 236
- 表示: 22529
- リポスト: 28
- ブックマーク: 277
- メモ: 中国語圏での同型投稿（claude-motion などのスキル）。英語圏以外にも広がっていることの根拠に留める。
- 関連: T06

- URL: https://x.com/samuelbushii/status/2126343336160055689
- 投稿日時: 2026-11-28 00:52 JST
- 著者: @samuelbushii
- いいね: 1666
- 表示: 297321
- リポスト: 131
- ブックマーク: 2403
- メモ: 「AI slop を消す 5 スキル」（Uizze、Anthropic frontend-design など）。表示 約 30 万で今月の T01 系で最大。タイトルの「デザイナーはもう不要」は誇張。
- 関連: T01

- URL: https://x.com/achxvi/status/2123016367125540918
- 投稿日時: 2026-11-18 20:32 JST
- 著者: @achxvi
- いいね: 950
- 表示: 45017
- リポスト: 119
- ブックマーク: 1453
- メモ: 「AI slop を消す 10 スキル」（Anti UI Slop、Impeccable、Taste Skill、Emil Kowalski のスキル）。同種のまとめ投稿が月内に複数（@Dionisselamii など）。
- 関連: T01

- URL: https://x.com/noahelhadedy/status/2125845290477306185
- 投稿日時: 2026-11-26 15:53 JST
- 著者: @noahelhadedy
- いいね: 932
- 表示: 52753
- リポスト: 85
- ブックマーク: 1434
- メモ: Claude Code 向けデザインスキルのランキング（frontend-design、Impeccable、Taste Skill、UI/UX Pro Max、Emil Kowalski）。T01 と T05 の手法がスキルとして流通していることの根拠。
- 関連: T01

- URL: https://x.com/naka_1717/status/2117415488750080082
- 投稿日時: 2026-11-03 09:36 JST
- 著者: @naka_1717
- いいね: 717
- 表示: 41301
- リポスト: 32
- ブックマーク: 716
- メモ: 「hallmark」が GitHub で週 +11,566 スター、「impeccable」が +12,017（11/2 時点、と投稿が主張）。スター増加数は投稿の主張で未確認。hallmark のリポジトリ（Nutlope/hallmark、Together AI 製、MIT）は Web で確認できた。
- 関連: T01

- URL: https://x.com/tetumemo/status/2121845684928475333
- 投稿日時: 2026-11-15 15:00 JST
- 著者: @tetumemo
- いいね: 262
- 表示: 20159
- リポスト: 16
- ブックマーク: 362
- メモ: 「スキルは 2,957 個入りのコレクションが出るほど増えていて、全部入れるより選ぶ」という日本語のまとめ。Emil Kowalski のスキルなど 3 つを推す。
- 関連: T01

- URL: https://x.com/thegreatola/status/2118592464496017876
- 投稿日時: 2026-11-06 15:32 JST
- 著者: @thegreatola
- いいね: 109
- 表示: 5776
- リポスト: 7
- ブックマーク: 68
- メモ: AGENTS.md に「不要な補助ラベルや説明を足さない。レイアウトに説明させる」と書け、という具体的な指示。小さいが実務の手順として使える。
- 関連: T01

- URL: https://x.com/x6sense/status/2122052638862705150
- 投稿日時: 2026-11-16 04:42 JST
- 著者: @x6sense
- いいね: 579
- 表示: 14525
- リポスト: 30
- ブックマーク: 395
- メモ: 「いま一番過大評価されている Web デザインのトレンドは？」という問い。AI 生成 UI と極端にクリーンなミニマルが「どこにでもある」と書く。反応は問いへのもので、主張の裏付けではない。
- 関連: T01

- URL: https://x.com/northspainn/status/2124571775342350832
- 投稿日時: 2026-11-23 03:32 JST
- 著者: @northspainn
- いいね: 1284
- 表示: 68629
- リポスト: 68
- ブックマーク: 2160
- メモ: 有名サイトの DESIGN.md を 1000 個以上集めたフォルダの紹介（スペイン語）。本人作ではないと明記。T02 と T05（参照駆動）の両方に関係。
- 関連: T02

- URL: https://x.com/codex_lab_/status/2119762819558392150
- 投稿日時: 2026-11-09 21:03 JST
- 著者: @codex_lab_
- いいね: 646
- 表示: 59248
- リポスト: 43
- ブックマーク: 889
- メモ: Meta が「AI エージェント向けデザインシステム」Astryx をオープンソース化、という速報。Web で確認: github.com/meta/astryx（MIT、ベータ、React 19 + StyleX、CLI が AGENTS.md / CLAUDE.md を書き、MCP も出す）。「13,000 以上のアプリ」は公式ブログの記述と一致。
- 関連: T02

- URL: https://x.com/figma/status/2117699180198342775
- 投稿日時: 2026-11-04 04:23 JST
- 著者: @figma
- いいね: 452
- 表示: 60167
- リポスト: 55
- ブックマーク: 183
- メモ: Figma 公式: Code Layers が全員に開放（11/4）。Figma ブログとヘルプで、全プランのオープンベータを確認。
- 関連: T04

- URL: https://x.com/figma/status/2117715202296648145
- 投稿日時: 2026-11-04 05:27 JST
- 著者: @figma
- いいね: 683
- 表示: 48296
- リポスト: 44
- ブックマーク: 303
- メモ: Figma 公式: Code Layers で prototype noodles を使って複雑なフローを組める、全員に提供。
- 関連: T04

- URL: https://x.com/figma/status/2120926665790681354
- 投稿日時: 2026-11-13 02:08 JST
- 著者: @figma
- いいね: 2074
- 表示: 148728
- リポスト: 200
- ブックマーク: 727
- メモ: Figma 公式: 3D transforms をオープンベータで公開（x/y/z 回転、パース、奥行き、Figma agent で作ってアニメート、Figma MCP で実装へ）。ヘルプ記事と Figma ブログで確認。関連: T13、T08、T07。
- 関連: 新規

- URL: https://x.com/ken_tbdz/status/2120769089543217618
- 投稿日時: 2026-11-12 15:42 JST
- 著者: @ken_tbdz
- いいね: 86
- 表示: 12065
- リポスト: 6
- ブックマーク: 45
- メモ: 3D 変形のベータを使った日本語の紹介。UI モックや立体的なビジュアルに使えそう、という評価。
- 関連: 新規

- URL: https://x.com/daniela_muntyan/status/2121276238618849375
- 投稿日時: 2026-11-14 01:17 JST
- 著者: @daniela_muntyan
- いいね: 204
- 表示: 12355
- リポスト: 10
- ブックマーク: 43
- メモ: 3D transforms でロンドンの地図を作り Figma Motion で動かした作例。
- 関連: 新規

- URL: https://x.com/miggi/status/2123513135864730031
- 投稿日時: 2026-11-20 05:25 JST
- 著者: @miggi
- いいね: 220
- 表示: 8999
- リポスト: 13
- ブックマーク: 74
- メモ: コンポーネント／インスタンスを 3D transforms と組み合わせた作例。
- 関連: 新規

- URL: https://x.com/figma/status/2120200083992105008
- 投稿日時: 2026-11-11 02:01 JST
- 著者: @figma
- いいね: 356
- 表示: 30376
- リポスト: 29
- ブックマーク: 116
- メモ: Figma 公式: Figma Motion の更新（スタイルのプレビュー、物理ベースのスプリング、Lottie 書き出しのプレビュー）。
- 関連: T07

- URL: https://x.com/figma/status/2117306375411818949
- 投稿日時: 2026-11-03 02:22 JST
- 著者: @figma
- いいね: 239
- 表示: 23571
- リポスト: 22
- ブックマーク: 71
- メモ: Figma 公式: Shader Town の更新（4K で書き出し、Code Layers へ書き出し）。T04 とも関係。
- 関連: T09

- URL: https://x.com/BenjaminUIX/status/2124126065870385636
- 投稿日時: 2026-11-21 22:01 JST
- 著者: @BenjaminUIX
- いいね: 899
- 表示: 34497
- リポスト: 88
- ブックマーク: 1307
- メモ: 「最近見つけたデザインツール 8 個」。ホログラフィックのカード箔をブラウザで再現するツールなど、シェーダー系の質感ツールが中心。リンク集で、各ツールの中身は本文から確認できない。
- 関連: T09

- URL: https://x.com/DODOREACH/status/2121219331681890314
- 投稿日時: 2026-11-13 21:31 JST
- 著者: @DODOREACH
- いいね: 19
- 表示: 1229
- リポスト: 1
- ブックマーク: 10
- メモ: 「コーディングアプリの UI は 6 か月前はサイドバー＋中央パネル、今はそれにディザと ASCII」という観察。小さいが、ディザ／ASCII が AI ツールの UI で定番化しつつあるという見方。
- 関連: T09

- URL: https://x.com/figma/status/2121287512434016415
- 投稿日時: 2026-11-14 02:02 JST
- 著者: @figma
- いいね: 280
- 表示: 35123
- リポスト: 22
- ブックマーク: 82
- メモ: Figma 公式: Specs が iOS アプリで閲覧・編集できるように。
- 関連: T16

- URL: https://x.com/figma/status/2124927673109762185
- 投稿日時: 2026-11-24 03:06 JST
- 著者: @figma
- いいね: 189
- 表示: 23887
- リポスト: 21
- ブックマーク: 59
- メモ: Figma 公式: Figma agent が FigJam と Slides でも使えるように。
- 関連: T03

- URL: https://x.com/michaelkolkov/status/2119211641082692045
- 投稿日時: 2026-11-08 08:33 JST
- 著者: @michaelkolkov
- いいね: 173
- 表示: 16713
- リポスト: 7
- ブックマーク: 218
- メモ: 「iOS 向けの Generative UI」。Web のデモに比べてモバイルが遅れている、という主張。
- 関連: T15

- URL: https://x.com/CopilotKit/status/2116580645149507928
- 投稿日時: 2026-11-01 02:18 JST
- 著者: @CopilotKit
- いいね: 94
- 表示: 5561
- リポスト: 11
- ブックマーク: 90
- メモ: CopilotKit: エージェントに UI 部品を渡すと、必要なときにテキストではなく Generative UI で返す。製品の宣伝。
- 関連: T15

- URL: https://x.com/hobdaydesign/status/2123153877117878731
- 投稿日時: 2026-11-19 05:38 JST
- 著者: @hobdaydesign
- いいね: 33
- 表示: 2633
- リポスト: 1
- ブックマーク: 11
- メモ: 反対の見方:「Generative UI は未来だ」から「未来ではない」へ、広く普及しないまま移った、という指摘。確度を上げない根拠として残す。
- 関連: T15

- URL: https://x.com/kgsi/status/2126996660819796066
- 投稿日時: 2026-11-29 20:08 JST
- 著者: @kgsi
- いいね: 20
- 表示: 1838
- リポスト: 1
- ブックマーク: 19
- メモ: 用意したコンポーネント候補から選ばせて画面を組む Generative UI の実践記事（azukiazusa）の紹介。日本語圏の実装例。
- 関連: T15

- URL: https://x.com/kazm_n18/status/2118177240144125965
- 投稿日時: 2026-11-05 12:03 JST
- 著者: @kazm_n18
- いいね: 81
- 表示: 4997
- リポスト: 6
- ブックマーク: 58
- メモ: 「2026 年の Web デザイントレンド 5 つ」: アンチグリッド（AI 生成の均一さへの反動）、ハンドクラフト要素（手描き、アナログの質感）、ダークモード標準化など。個人のまとめで出典なし。T11 とは方向が逆（ダーク標準化）。
- 関連: 新規

- URL: https://x.com/dariusdan/status/2124928867840282873
- 投稿日時: 2026-11-24 03:11 JST
- 著者: @dariusdan
- いいね: 258
- 表示: 11129
- リポスト: 9
- ブックマーク: 93
- メモ: デザインの流行の年表（2026 Liquid Glass、2027 は「手描きで人の手によるもの、だといい」）。願望の形で、根拠にはならない。T10、T17 の位置づけの参考。
- 関連: 新規

- URL: https://x.com/Aprilzz423/status/2121230899585163346
- 投稿日時: 2026-11-13 22:17 JST
- 著者: @Aprilzz423
- いいね: 729
- 表示: 38087
- リポスト: 53
- ブックマーク: 739
- メモ: アイソメトリックの手描き風イラスト 500 点がブランド色で動く SVG（Colorfigures UI）の宣伝。T08 と手描き系の新規候補の両方に関係。
- 関連: T08

- URL: https://x.com/0xnicc0/status/2125945322773868857
- 投稿日時: 2026-11-26 22:30 JST
- 著者: @0xnicc0
- いいね: 135
- 表示: 9706
- リポスト: 20
- ブックマーク: 214
- メモ: 「コードを手描きに見せる」リポジトリ 12 個の紹介。手描き風の表現をエージェントで作る流れ。リポジトリ一覧型の宣伝。
- 関連: 新規

- URL: https://x.com/ArtemiuLebedev/status/2125235490240487714
- 投稿日時: 2026-11-24 23:30 JST
- 著者: @ArtemiuLebedev
- いいね: 144
- 表示: 2990
- リポスト: 6
- ブックマーク: 60
- メモ: Three.js / WebGL を使った製薬会社サイトの公開告知。反応は小さい。同じ月に GSAP の Site of the Day でも Three.js / WebGL のサイトが続いている。
- 関連: T13

## 検索したが項目にしなかったもの

- https://x.com/figma/status/2122460954499936447（2026-11-17 07:44 JST、いいね 4586、表示 112321）: Figma 公式の「Buttons」。ミーム投稿で手法の根拠にならない
- https://x.com/Moto/status/2117232787849928729（2026-11-02 21:30 JST、いいね 532、表示 18975）: Motorola の端末カラー（PANTONE 名）の宣伝。UI の配色トレンドではない
- https://x.com/yu1dot/status/2119994196526592382（2026-11-10 12:22 JST、いいね 678、表示 25145）: 個人の制作実績の紹介。トレンドの根拠にならない
- https://x.com/emilylai/status/2122546370586251664（2026-11-17 13:24 JST、いいね 675、表示 53723）: 本文がリンクだけ
- https://x.com/figma/status/2123121143452414148（2026-11-19 03:28 JST、いいね 176、表示 30416）: Config 2027 のチケット告知。手法ではない
- https://x.com/figma/status/2118751599312937096（2026-11-07 02:05 JST、いいね 608、表示 43819）: Figma の AI 画像編集（オブジェクトの切り抜き・消去）。デザイン表現の手法ではないため見送り
- https://x.com/Techwithyami/status/2126682754515435894（2026-11-28 23:20 JST、いいね 82、表示 6589）: Liquid Glass を同じ文で繰り返すだけ
- https://x.com/thegreatest_sv/status/2118374136799985771（2026-11-06 01:05 JST、いいね 137、表示 10096）: 「Web デザイナーは 2027 年に備えていない」型の煽り。具体的な手法の記述が薄い
- 「Opus 5.5 / Fable 5.2 に渡す N 個のリポジトリ」型の同種投稿（@woodxbt、@0xsoul、@renproton、@m4lkxx、@seeconvm、@dyfwsammy など）は代表だけを上に載せ、残りは重複として見送り。
- 「AI slop を消す N スキル」型の同種投稿（@Dionisselamii、@maxinspo、@Sujay__Raj など）も代表だけを載せ、残りは重複として見送り。
