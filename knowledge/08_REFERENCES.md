# Review Policy — 品質を高めるためのレビュー — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/08_REVIEW_POLICY.md) · [実践ガイド](../guidelines/08_REVIEW_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–3 | 要求・設計・安全性・複雑度・テストを確認 | RL Design / Functionality / Complexity / Tests | 根拠 | レビュー対象を具体的な品質観点で確認する。 |
| 1–3 | 概要から読み、詳細配置を確認する | CC 第3章; RC 第10–12章 | 応用 | SLAP をレビューに適用する。 |
| 1–3 | 設計時の要件漏れ・矛盾・検証条件 | CO 第7章; AG 原則4・6; AI 開始フェーズ | 応用 | 実装前の対話と受入条件の確認。 |
| 4–5 | 指摘の重大度を区別する | RV Principles; RM Labels | 応用 | Must fix / Should consider / Optional / Question / Preference の分類は独自。 |
| 4–5 | 根拠と改善効果を示し、選好を強制しない | RV Principles; RM Courtesy / Explain Why | 根拠 | 客観的な品質と個人的な選好を区別する。 |
| 4–5 | 方針の周知と人格の尊重 | RM Courtesy; PS 研究概要 | 応用 | 周知確認は独自のレビュー手順。 |
| 6–7 | Lint の根本原因と仕様維持を確認 | RF カタログ; RL Complexity / Tests; SL Rules | 応用 | 警告件数を品質の代理指標にしない。 |
| 8–9 | 繰り返す指摘を仕組みに還元 | AG 原則12; CO 第14章; RM Explain Why | 独自 | 基準・テンプレート・自動化への還元は組織固有。 |

## 出典一覧

- **RL**：[ Google Engineering Practices — レビュー観点 ](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **CO**：[ Clean Coder（Robert C. Martin、日本語版2018） ](https://www.books.or.jp/book-details/9784048930642)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- **AI**：[ AWS — AI駆動開発ライフサイクル ](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
- **RV**：[ Google Engineering Practices — レビュー基準 ](https://google.github.io/eng-practices/review/reviewer/standard.html)
- **RM**：[ Google Engineering Practices — コメントの書き方 ](https://google.github.io/eng-practices/review/reviewer/comments.html)
- **PS**：[ Amy Edmondson, Psychological Safety and Learning Behavior in Work Teams (1999), pp.350–383 ](https://dash.harvard.edu/entities/publication/13a7b031-0fdd-45ec-a7e0-2b80e2bc679f)
- **RF**：[ Martin Fowler — Refactoring 第2版・公式カタログ ](https://refactoring.com/catalog/)
- **SL**：[ SwiftLint 公式ドキュメント・ルール一覧 ](https://realm.github.io/SwiftLint/index.html)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
- SL 補足：[Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html)
