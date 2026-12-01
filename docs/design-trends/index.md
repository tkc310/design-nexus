# 索引

全月の一覧です。直近月の要約は [latest.md](latest.md)、集め方は [COLLECTING.md](COLLECTING.md) です。次の空き ID は **T20** です。

初出は、この DB に項目を立てた月です。時期は、本文の「トレンド時期」を索引用に短くしたものです。状態の意味は [README.md](README.md) にあります。

## タグ索引

| タグ | 意味 | ID |
|---|---|---|
| `#expression` | デザイン表現(見た目、文字、配置、色、動きの表現)。開発フロー、デザイン原則、操作のパターンは含めない。提案のときにスキルが候補にする | [T07](trends/T07-motion-as-information.md) [T08](trends/T08-exploded-view.md) [T09](trends/T09-dither-ascii-shader.md) [T10](trends/T10-liquid-glass.md) [T11](trends/T11-light-mode.md) [T12](trends/T12-editorial-type.md) [T13](trends/T13-immersive-3d.md) [T17](trends/T17-bento-grid.md) [T18](trends/T18-vivid-retro.md) [T19](trends/T19-ui-3d-transform.md) |
| `#workflow` | 制作プロセス | [T02](trends/T02-design-md.md) [T03](trends/T03-vibe-design.md) [T04](trends/T04-design-in-code.md) [T05](trends/T05-reference-driven.md) [T16](trends/T16-spec-handoff.md) |
| `#visual` | 見た目のスタイル | [T01](trends/T01-anti-ai-slop.md) [T08](trends/T08-exploded-view.md) [T09](trends/T09-dither-ascii-shader.md) [T10](trends/T10-liquid-glass.md) [T11](trends/T11-light-mode.md) [T13](trends/T13-immersive-3d.md) [T18](trends/T18-vivid-retro.md) [T19](trends/T19-ui-3d-transform.md) |
| `#motion` | 動き | [T06](trends/T06-agent-motion.md) [T07](trends/T07-motion-as-information.md) |
| `#typography` | 文字 | [T12](trends/T12-editorial-type.md) |
| `#layout` | 配置 | [T12](trends/T12-editorial-type.md) [T17](trends/T17-bento-grid.md) |
| `#color` | 色 | [T11](trends/T11-light-mode.md) [T18](trends/T18-vivid-retro.md) |
| `#interaction` | 操作とフィードバック | [T07](trends/T07-motion-as-information.md) [T13](trends/T13-immersive-3d.md) [T14](trends/T14-agent-ux.md) [T15](trends/T15-generative-ui.md) |
| `#ai-agent` | エージェントと一緒に作るときに関係する | [T01](trends/T01-anti-ai-slop.md) [T02](trends/T02-design-md.md) [T03](trends/T03-vibe-design.md) [T05](trends/T05-reference-driven.md) [T06](trends/T06-agent-motion.md) [T08](trends/T08-exploded-view.md) [T14](trends/T14-agent-ux.md) [T15](trends/T15-generative-ui.md) |
| `#system` | デザインシステム | [T02](trends/T02-design-md.md) [T16](trends/T16-spec-handoff.md) |
| `#anti-pattern` | 避けたいもの | [T01](trends/T01-anti-ai-slop.md) |
| `#mature` | 定番化・沈静化している | [T17](trends/T17-bento-grid.md) |

## ID 索引

| ID | 名前 | タグ | 時期 | 確度 | 状態 | 初出 | 最終更新 |
|---|---|---|---|---|---|---|---|
| [T01](trends/T01-anti-ai-slop.md) | アンチ AI スロップ／"taste" | #anti-pattern #ai-agent #visual | 2026-08〜（10〜11 月にスキルのまとめ） | 高 | rising | 2026-10 | 2026-11 |
| [T02](trends/T02-design-md.md) | DESIGN.md／エージェントが読めるデザインシステム | #system #ai-agent #workflow | 2026-04 仕様公開、6 月に Astryx、8〜11 月に紹介 | 高 | rising | 2026-10 | 2026-11 |
| [T03](trends/T03-vibe-design.md) | Vibe design（プロンプト駆動デザイン） | #workflow #ai-agent | 2026-08〜（11-23 に FigJam と Slides） | 中〜高 | steady | 2026-10 | 2026-11 |
| [T04](trends/T04-design-in-code.md) | Design in code／デザインエンジニアリング | #workflow | 継続中（10 月に Code Layers、11 月に到達と Dev Mode） | 高 | rising | 2026-10 | 2026-11 |
| [T05](trends/T05-reference-driven.md) | リファレンス駆動デザイン | #workflow #ai-agent | 2026-08〜 | 中〜高 | steady | 2026-10 | 2026-11 |
| [T06](trends/T06-agent-motion.md) | エージェントによるモーションデザイン（HTML→動画） | #motion #ai-agent | 2026-10 上旬に急拡散、11 月も同型が続く | 高 | rising | 2026-10 | 2026-11 |
| [T07](trends/T07-motion-as-information.md) | 「情報としてのモーション」と CSS ネイティブの動き | #motion #interaction #expression | 2026 通年（Interop 2026） | 高 | steady | 2026-10 | 2026-11 |
| [T08](trends/T08-exploded-view.md) | 技術イラスト／分解図・アイソメトリック | #visual #ai-agent #expression | 2026-10 中旬〜 | 高 | rising | 2026-10 | 2026-11 |
| [T09](trends/T09-dither-ascii-shader.md) | ディザ／ASCII／シェーダーのテクスチャ | #visual #expression | 2026-08〜11 | 中 | steady | 2026-10 | 2026-11 |
| [T10](trends/T10-liquid-glass.md) | Liquid Glass／グラスモーフィズム | #visual #expression | 2025-06 発表、2026 年に各 OS へ波及 | 高 | steady | 2026-10 | 2026-11 |
| [T11](trends/T11-light-mode.md) | ライトモード回帰 | #color #visual #expression | 2025〜2026 | 中 | steady | 2026-10 | 2026-11 |
| [T12](trends/T12-editorial-type.md) | エディトリアルな密度と、差別化手段としてのタイポグラフィ | #typography #layout #expression | 2025〜2026 | 中 | steady | 2026-10 | 2026-11 |
| [T13](trends/T13-immersive-3d.md) | 3D／WebGL の没入型サイト | #visual #interaction #expression | 2026 通年 | 中〜高 | steady | 2026-10 | 2026-11 |
| [T14](trends/T14-agent-ux.md) | エージェント UX パターン（意図プレビュー・承認ゲート） | #interaction #ai-agent | 2026 下期 | 高 | rising | 2026-10 | 2026-11 |
| [T15](trends/T15-generative-ui.md) | Generative UI | #interaction #ai-agent | 2026 下期 | 中 | rising | 2026-10 | 2026-11 |
| [T16](trends/T16-spec-handoff.md) | Spec 駆動のデザイン受け渡し | #workflow #system | 2026-10〜（11 月に iOS の告知） | 中〜高 | rising | 2026-10 | 2026-11 |
| [T17](trends/T17-bento-grid.md) | Bento grid | #layout #mature #expression | 2023〜（定番化） | 中 | mature | 2026-10 | 2026-11 |
| [T18](trends/T18-vivid-retro.md) | ビビッド配色、レトロ・Y2K・レトロフューチャー | #color #visual #expression | 2026（レポート上） | 低〜中 | steady | 2026-10 | 2026-11 |
| [T19](trends/T19-ui-3d-transform.md) | UI の 3D 変形・パースペクティブ | #visual #expression | 2026-11-12〜 | 中〜高 | rising | 2026-11 | 2026-11 |
