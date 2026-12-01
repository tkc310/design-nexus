# T01. アンチ AI スロップ／"taste"

[索引](../index.md) · [2026-10 のスナップショット](../monthly/2026-10.md) · [2026-11 のスナップショット](../monthly/2026-11.md)

- **ID**: T01
- **タグ**: #anti-pattern #ai-agent #visual
- **概要**: AI が生成した UI に共通して出る既定値の組み合わせを「AI スロップ」と呼び、意図的に避ける動き。2026 年のデザイン界の合言葉は「taste（審美眼）」になった。
- **特徴・適用方法**:
  - 典型的な兆候（tells）: インディゴ〜紫のグラデーション、何も指定しない Inter、同じ形の 3 枚のフィーチャーカード、角丸と影が 1 種類だけ、全体の中央揃え、見出しの上の eyebrow ラベル、カードの中のカード、絵文字アイコン、中身のない見出しコピー。
  - 対処は次の順です。まずフォントを決める。色は装飾ではなく意味で使う（primary、warning など）。角丸に階層をつける。フォーカス状態をデザインする。同じ形のカードを並べない。
  - 紫や Inter 自体が悪いわけではありません。Stripe は紫、Linear は Inter を使っています。問題は、決めずに既定値のまま使うことです。単一のスコアに最適化しすぎると、今度は別の形で均質化します。
  - 日本語圏では「AI 感」ではなく「テンプレート感」として捉えるほうが有用だ、という指摘もあります。
  - NN/g の記事（2026-10-23 公開。調査は 2026-08-24〜09-11、有効回答 521、便宜的サンプル）では、導入の障壁の最多が出力品質（54%）、次いでデータプライバシー（50%）。自由記述には、他人の AI 出力を直す負担として slop という語が出る。感情の平均は 5 点中 3.57。時短の自己報告と、仕上がりへの不満が同時にある。
  - 2026-11 は、回避の手順が個別の投稿より「スキルを N 個入れる」というまとめとして回っている。名前が繰り返されるのは Hallmark、Impeccable、Taste Skill、Anthropic の frontend-design、Emil Kowalski のスキル。まとめのタイトルには「デザイナーはもう不要」のような誇張がある。同型の投稿は多く、ソースは反応の大きい代表だけを載せている。
  - Hallmark（nutlope/hallmark）は、2026-12-01 に GitHub の公開ページで確認した。Together AI 製、MIT、Claude Code / Cursor / Codex 向けのスキルで、ブラウザ上の lint（sloplint）を持つ。その時点のスターは ★63,599。10 月の本文に Hallmark のスター数は無い。11-03 の投稿が主張する週次 +11,566 と、Impeccable の週次 +12,017 は、投稿の数字で未確認。
  - 実務の指示として、AGENTS.md に「不要な補助ラベルや説明を足さない。レイアウトに説明させる」と書く、という投稿がある。反応は小さい。
- **向く場面**: AI で生成した LP、SaaS の UI、プロトタイプの仕上げとレビュー。
- **避ける場面**: チェックリストを機械的に当てはめるだけになるとき。ブランドがすでに紫や Inter を体系的に使っているとき。
- **代表例**: Impeccable（検出器）、Hallmark（ブラウザで lint。2026-12-01 に GitHub の公開ページで ★63,599、MIT、Together AI 製）、Taste Skill（frame check）、hankimis/ai-design-tells（Tell Score）
- **ソース**:
  - [X: @AIHighlight 2026-08-12](https://x.com/AIHighlight/status/2087213301130236311) L57 / V15,801
  - [X: @rajanndube 2026-08-10「2026: taste」](https://x.com/rajanndube/status/2086531125338685715) L9
  - [X: @masaru21 2026-09-05「AI 感よりテンプレート感」](https://x.com/masaru21/status/2096028491628355669) L102 / V16,085
  - [X: @kazm_n18 2026-10-09](https://x.com/kazm_n18/status/2108392512989925715) L14
  - [X: Hallmark が Trending、2026-10-27](https://x.com/trending_repos/status/2115052997134741743) L338 / V28,170 / RT31 / BM508（2026-11-01 10:07 JST）
  - [X: @rwspatin 2026-10-04](https://x.com/rwspatin/status/2106437552844444129) L53 / V79,360 / RT3 / BM43（2026-11-01 10:07 JST）。紫グラデーション、Inter、角丸カード、絵文字アイコンを列挙し、frontend-design スキルと Impeccable を紹介。いいねは小さく、表示は大きい。
  - [X: @codex_lab_ 2026-10-27、MotionSites](https://x.com/codex_lab_/status/2114738908424741148) L1,030 / V63,531 / RT55 / BM1,071（2026-11-01 10:07 JST）。アンチ AI スロップのスキル告知。スキルの中身は未確認。
  - [NN/g「AI in UX」2026-10-23](https://www.nngroup.com/articles/ai-in-ux-survey-26/)
  - [Spot the slop](https://www.mania.design/blog/spot-the-slop-a-ui-designers-guide-to-fixing-ai-defaults/)
  - [AI slop design tells](https://www.925studios.co/blog/ai-slop-design-tells)
  - [27 tells と、202 サイトによる較正](https://labs.iovstudio.kr/papers/ai-design-tells.pdf)
  - [X: @samuelbushii 2026-11-28](https://x.com/samuelbushii/status/2126343336160055689) L1,666 / V297,321 / RT131 / BM2,403（2026-12-01 10:08 JST 頃）。「AI slop を消す 5 スキル」。表示はこの月の T01 系で最大。タイトルの誇張は投稿の主張。
  - [X: @achxvi 2026-11-18](https://x.com/achxvi/status/2123016367125540918) L950 / V45,017 / RT119 / BM1,453（2026-12-01 10:08 JST 頃）。10 スキルのまとめ。同型は他にもある。
  - [X: @noahelhadedy 2026-11-26](https://x.com/noahelhadedy/status/2125845290477306185) L932 / V52,753 / RT85 / BM1,434（2026-12-01 10:08 JST 頃）。Claude Code 向けのランキング。参照を渡す側は [T05](T05-reference-driven.md)。
  - [X: @naka_1717 2026-11-03](https://x.com/naka_1717/status/2117415488750080082) L717 / V41,301 / RT32 / BM716（2026-12-01 10:08 JST 頃）。週次のスター増加は投稿の主張で未確認。
  - [X: @tetumemo 2026-11-15](https://x.com/tetumemo/status/2121845684928475333) L262 / V20,159 / RT16 / BM362（2026-12-01 10:08 JST 頃）。日本語。2,957 個という件数は投稿の主張。
  - [X: @thegreatola 2026-11-06](https://x.com/thegreatola/status/2118592464496017876) L109 / V5,776 / RT7 / BM68（2026-12-01 10:08 JST 頃）。補助ラベルを足さない、という指示。
  - [X: @x6sense 2026-11-16](https://x.com/x6sense/status/2122052638862705150) L579 / V14,525 / RT30 / BM395（2026-12-01 10:08 JST 頃）。「過大評価されているトレンドは？」という問い。反応は問いへのもので、主張の裏付けにはしない。
  - [Hallmark（nutlope/hallmark）](https://github.com/nutlope/hallmark)。2026-12-01 に公開ページを確認。★63,599、MIT、Together AI 製。
- **トレンド時期**: 2026-08 から増え、2026-10 下旬に Hallmark、Impeccable、Taste が GitHub Trending 入りした。2026-11 も「スキルを N 個」というまとめが続いている。
- **確度**: 高

- **状態**: rising

## 更新履歴

- 2026-10: 初収録。本文は 2026-10 下旬をピークとしているので、状態は rising。確度は高。
- 2026-10（記録 2026-11-01）: Hallmark の反応数を更新。前の値は 2026-10-31 12:45 JST 頃の L338（表示などは当時未記録）。1 日でいいねは動いていない。NN/g の調査と、スキル告知の投稿を追加。MotionSites の中身は未確認。@shadcn の「you are the moat」（L1,252）はデザイン手法の根拠にならないのでソースに入れていない。状態は rising のまま、確度は高のまま。
- 2026-11（記録 2026-12-01）: 「スキルを N 個」というまとめが続いた。表示が約 30 万の投稿がある。Hallmark のリポジトリは確認し、週次のスター増加は未確認のまま残した。10 月の反応数は取り直していない。状態は rising のまま、確度は高のまま。
