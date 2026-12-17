**日本語** | [English](2026-meta-muse-image-video-2-vdp.md)

# Meta Muse Image 2・Video 2とVDPの証跡

## 概要

Metaは2026年12月16日、Muse Image 2とMuse Video 2を発表した。画像の生成・編集や、音声付き動画の生成・編集・延長を、MuseやMeta Model API、Muse Codeで使える。脆弱性開示プログラム（VDP）では、架空素材で作ったことを明示した説明用の補助図や動画に使える可能性がある。観測された挙動の根拠には、実際の画面収録や関連記録を使う。[Metaの発表](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)・[研究チームの作例](https://research.meta.ai/blog/muse-video2-and-image2)・[Bugcrowdの報告ガイド](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/)

## 実務向け6行

1. Image 2は説明用の補助図に使う。APIは文章から画像を生成し、編集や合成に最大10枚の参照画像を使える。図を添える場合は架空のラベルやダミーデータを使い、「AI生成の説明図」と明示する。[画像API](https://dev.meta.ai/docs/muse-image)
2. Video 2は実写の証跡と明確に区別できる説明素材に使う。APIの1ジョブは音声付きの4〜30秒のクリップを返す。延長や編集で生成された部分が説明用だと、映像内で分かるようにする。[動画API](https://dev.meta.ai/docs/muse-video)
3. PoC動画の証跡には、実際に観測した挙動の画面収録を使う。原本はプログラムが認める場所に保管する。提出用の複製に必要なマスクや注釈をローカルで加え、判断に関わる加工を明記し、指定の窓口で提出する。[Bugcrowdの報告ガイド](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/)・[公開方針](https://docs.bugcrowd.com/researchers/disclosure/disclosure/)
4. 報告先の証跡要件を確認する。Bugcrowdは運営者のシステム上で挙動が分かる動画やスクリーンショットを薦める。HackerOneは検証済みで再現可能な報告を求め、動画だけの提出は不十分とする。画面収録には必要な説明と、機密情報を除いた裏付けを添える。[Bugcrowdの報告ガイド](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/)・[HackerOneの行動規範](https://www.hackerone.com/policies/code-of-conduct)
5. 未公開の調査結果や機微なキャプチャは、許可された経路で扱う。Metaの資料では、有効化されたチームの所定のImage 2リクエストはゼロデータ保持の対象。Video 2は対象外で、動画APIは完成した動画をジョブ終了後30日間ダウンロード可能としている。クラウド編集に送る前に、プログラムの許可とデータの取扱いを確認する。[MetaのZDR資料](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention)・[動画API](https://dev.meta.ai/docs/muse-video)
6. 来歴情報は作成・編集履歴を確認するために使う。ラベルやContent Credentialsは素材の由来を判断する助けになる。指摘を裏付けるのは実際のキャプチャと関連記録。提出用の複製は映像に加え、音声と表示されるメタデータにも機微な情報が残っていないか確認する。[C2PA解説](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html)

## 出典と確認範囲

- 2026年12月18日JSTに、Metaの発表、研究チームの作例、画像・動画API、ZDR資料、HackerOneとBugcrowdの公開ガイドを確認した。補足の説明素材を添付できるかは、個別プログラムの規程による。[Metaの発表](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)・[作例](https://research.meta.ai/blog/muse-video2-and-image2)
- 画像・動画の生成や報告の提出は行っていない。個別プログラムでの受理、契約ごとのデータ処理、すべての出力経路での来歴情報の付与は未確認。

関連ノートとして、[Googleの12月アップデートとコンテンツの来歴](../articles/2026-google-cloud-gemini-december-platform-updates.ja.md)と[Anthropic EFSの保存経路とZDRの範囲](../security-governance/2026-anthropic-efs-customer-zdr.ja.md)を参照。

[テーマ索引](README.ja.md)
