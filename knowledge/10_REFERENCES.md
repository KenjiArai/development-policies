# Development Process Policy — 開発活動の設計と継続的改善 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/10_DEVELOPMENT_PROCESS_POLICY.md) · [実践ガイド](../guidelines/10_DEVELOPMENT_PROCESS_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–3 | 要求と手段、受入条件を区別 | CO 第7章; AG 原則1・4・10 | 応用 | 共通仕様の変更と案件固有の変更を確認する。 |
| 1–3 | 分業の契約と判断権限 | PP 6.2; AG 原則5・11 | 応用 | 自律性の前提となる環境を用意する。 |
| 4–6 | Working Skeleton、Unit / Bolt | AI 開始・構築フェーズ; AB Walking Skeleton / Unit / Bolt | 応用 | AWSの概念を参照し、LiVIPERの実装先・仮実装管理に具体化する。 |
| 4–6 | 小さく実装・検証・統合 | AG 原則3・7; CI; PP 5.5 | 根拠 | 短い反復で実装の価値を確認する。 |
| 7 | AIと人間の協働・設計確認 | AI 人間による検証・フェーズ; AB Mob Elaboration | 応用 | 人間の承認、要件漏れ確認の具体的手順は独自。 |
| 7 | 日本語による実装定義 | CC 第3章; RC 第12章; AI コンテキスト | 独自 | 自然言語の定義方式・構造・外部依存の委譲は独自。 |
| 8–11 | 設計 ID と要求・実装・検証の追跡 | AI 成果物の永続化 | 独自 | 採番粒度やID運用は AWS が指定するものではない。 |
| 8–11 | 知見を構造・ポリシー・環境へ還元 | AG 原則12; CO 第14章 | 応用 | 継続改善を組織の資産管理へ展開する。 |

## 出典一覧

- **CO**：[ Clean Coder（Robert C. Martin、日本語版2018） ](https://www.books.or.jp/book-details/9784048930642)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **AI**：[ AWS — AI駆動開発ライフサイクル ](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
- **AB**：[ AWS — AI-DLC日本語版学習コース ](https://aws.amazon.com/jp/blogs/news/aidlc-aws-skill-builder/)
- **CI**：[ Martin Fowler — Continuous Integration ](https://martinfowler.com/articles/continuousIntegration.html)
- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
