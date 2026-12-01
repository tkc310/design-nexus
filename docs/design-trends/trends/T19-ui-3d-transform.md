# T19. UI の 3D 変形・パースペクティブ

[索引](../index.md) · [2026-11 のスナップショット](../monthly/2026-11.md)

- **ID**: T19
- **タグ**: #visual #expression
- **概要**: 文字、画像、フレームを、X / Y / Z の回転と奥行き、親のパースペクティブで立体的に置く表現。WebGL でサイト全体を没入させる [T13](T13-immersive-3d.md) とは分け、デザインツール上の 2.5D と、それに対応する CSS の transform として扱う。
- **特徴・適用方法**:
  - 2026-11-12、Figma は 3D transform と Perspective をオープンベータにした。全プランの Full シートで、ファイルの編集権限が要る。ベクトル、画像、フレーム、コンポーネント、テキストに掛けられ、効果は非破壊で、元のオブジェクトは編集できる。シェーダーの塗りも、変形したレイヤーと一緒に描かれる、とヘルプは書く。
  - 親フレームに Perspective を掛け、子の Depth で前後を分ける。回転の原点は変えられる。入れ子を同じ 3D 空間に残す設定がある。ヘルプの用例は、傾けたモックアップ、空間に物を並べること、カードをめくること。
  - Figma は、Dev Mode で CSS の transform（各軸の回転と奥行き）をコピーでき、Figma MCP からコーディングエージェントが読み書きできる、と書いている。CSS の出力そのものは、この更新では再実行していない。CSS の 3D transform 自体は、この月より前からある。
  - プラグイン API（2026-11-12、Version 1, Update 142）は `transform3d`、`transformOrigin`、`scene3d` と、モーションのキーフレームをベータで公開している。API は変わる、と書いている。
  - 公式ブログの作例は、文字を空間に並べる、カードを傾けて積む、ベクトルで立体のイラストを作る、である。シェーダーや Figma Motion と組み合わせ、ブランドスタジオがローンチ動画をキャンバス上で作った記録である。出荷された他社プロダクトの計測ではない。
- **向く場面**: ヒーロー、ローンチのビジュアル、モックアップを傾ける、カードをめくる、説明のための空間的なレイアウト。
- **避ける場面**: 情報が密な業務 UI。`prefers-reduced-motion` を欠いた回転。奥行きだけで情報の階層を伝えること。性能の厳しい画面で、CSS の 3D を重ねること。
- **代表例**: Figma の 3D transform と Perspective（2026-11-12、オープンベータ）。公式ブログのブランドスタジオの作例。個別の出荷プロダクト名は、この月のソースには無い。
- **ソース**:
  - [Figma ブログ 2026-11-12](https://www.figma.com/blog/how-3d-transforms-and-figmas-agent-brought-a-launch-video-to-life/)
  - [Figma ヘルプ](https://help.figma.com/hc/en-us/articles/44568893374999-Use-3D-transform-and-perspective-effects-in-Figma-Design)
  - [ベータ機能の一覧](https://help.figma.com/hc/en-us/articles/4406787442711-What-Figma-features-are-in-beta)
  - [Figma release notes（2026-11-12）](https://www.figma.com/release-notes/)
  - [Plugin API、Version 1 Update 142（2026-11-12）](https://developers.figma.com/docs/plugins/updates/2026/11/12/version-1-update-142/)
  - [X: @figma 2026-11-13](https://x.com/figma/status/2120926665790681354) L2,074 / V148,728 / RT200 / BM727（2026-12-01 10:08 JST 頃）。オープンベータの公式投稿。
  - [X: @ken_tbdz 2026-11-12](https://x.com/ken_tbdz/status/2120769089543217618) L86 / V12,065 / RT6 / BM45（2026-12-01 10:08 JST 頃）。日本語の紹介。入力のメモは、UI モックや立体的なビジュアルに使えそう、という評価と要約する。本文は開いていない。
  - [X: @daniela_muntyan 2026-11-14](https://x.com/daniela_muntyan/status/2121276238618849375) L204 / V12,355 / RT10 / BM43（2026-12-01 10:08 JST 頃）。入力のメモは、ロンドンの地図を作り Figma Motion で動かした作例、と要約する。ファイルは開いていない。
  - [X: @miggi 2026-11-20](https://x.com/miggi/status/2123513135864730031) L220 / V8,999 / RT13 / BM74（2026-12-01 10:08 JST 頃）。入力のメモは、コンポーネントとインスタンスを組み合わせた作例、と要約する。ファイルは開いていない。
- **トレンド時期**: 2026-11-12〜（Figma 上のオープンベータ。CSS の 3D transform 自体はこれより前からある）
- **確度**: 中〜高。公式のブログ、ヘルプ、リリースノート、プラグイン API が互いに食い違わず、期間内の公式投稿と作例がある。画面にどれだけ入ったかは、Figma のキャンバス上の作例と、CSS へ写せるという公式の説明が中心で、独立した業界レポートは無い。高にはしない。

- **状態**: rising

## 更新履歴

- 2026-11（記録 2026-12-01）: 初収録。11-12 に公式のオープンベータがあり、同月に作例の投稿が続いたので、状態は rising。出荷されたプロダクトへの普及は測っていないので、確度は中〜高。WebGL の没入型サイト（T13）とは分けた。
