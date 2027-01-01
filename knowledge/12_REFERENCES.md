# AI Implementation Policy — AI による実装・レビューの行動基準 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/12_AI_IMPLEMENTATION_POLICY.md) · [実践ガイド](../guidelines/12_AI_IMPLEMENTATION_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1 | 事前条件・不変条件・事後条件 | PP 6.2 | 応用 | Design by Contract を AI の作業契約へ転用した独自方針。実行時の強制保証ではない。 |
| 1 | 要件不足の確認・人間の承認 | AI 人間による検証・開始フェーズ; AB Mob Elaboration | 応用 | AI の提案と人間の承認を区別する。 |
| 1 | 自己レビュー・検証・未確認事項の報告 | RL Design / Tests; UT 4.1–4.4; AI 人間による検証 | 独自 | 自己レビューの具体的な報告契約は独自。AI の報告は検証の代替ではない。 |
| 2–4 | 既存責務・依存・構造を優先する | CA 第7・11・17・26章; PP 2.1・2.3 | 応用 | AI による無断の役割追加を抑制する。 |
| 2–4 | 必要な原本だけを参照する | PP 2.1・2.2; AI コンテキスト | 独自 | Skill の参照ナビ・読み込み範囲は独自。 |
| 5 | 日本語実装定義の意味を維持する | RC 第12章; PP 6.2; AI 成果物の永続化 | 独自 | 手順・順序・条件・副作用の変換規約は独自。 |
| 5 | 外部仕様・対象バージョン・実環境を確認 | CC 第8章; UT 8.1–8.3; CA 第30–32章 | 応用 | APIの具体的な根拠は作業ごとの一次資料で確認する。 |
| 5.4 | Lint の警告を理由に挙動・契約を壊さない | RF カタログ; UT 4.2; SL Rules | 応用 | 静的解析に対する品質維持と再検証の原則。 |
| 5.4 | 閾値・baseline・disable を無断変更しない | SL Configuration | 独自 | 承認条件と例外運用は Coding Policy を原本とする。 |

## 出典一覧

- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **AI**：[ AWS — AI駆動開発ライフサイクル ](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
- **AB**：[ AWS — AI-DLC日本語版学習コース ](https://aws.amazon.com/jp/blogs/news/aidlc-aws-skill-builder/)
- **UT**：[ 単体テストの考え方/使い方（Vladimir Khorikov、2022、日本語版） ](https://book.mynavi.jp/ec/products/detail/id=134252)
- **RL**：[ Google Engineering Practices — レビュー観点 ](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **RF**：[ Martin Fowler — Refactoring 第2版・公式カタログ ](https://refactoring.com/catalog/)
- **SL**：[ SwiftLint 公式ドキュメント・ルール一覧 ](https://realm.github.io/SwiftLint/index.html)
- SL 補足：[Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
