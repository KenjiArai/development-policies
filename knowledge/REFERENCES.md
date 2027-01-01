# ポリシー別・理論的根拠の参照マップ

2026-12-14 / Draft

各表は現行の短い判断基準の項番に対応する。詳細ガイドの全段落を逐語的に出典検証したものではない。

| 文書 | 対応表 | 主な出典 |
|---|---|---|
| [Communication Policy — 心理的安全性と協働の基本原則](../principles/01_COMMUNICATION_POLICY.md) | [01 対応表](01_REFERENCES.md) | CO / AG / PS / PP / RM |
| [Engineering Principles — 設計判断の基本思想](../principles/02_ENGINEERING_PRINCIPLES.md) | [02 対応表](02_REFERENCES.md) | RC / PP / AG / PS / CA |
| [Architecture Rules — 構造と責務](../policies/03_ARCHITECTURE_RULES.md) | [03 対応表](03_REFERENCES.md) | CA / PP / SW / CC / SG |
| [Architecture Placement Policy — 何をどこに実装するか](../policies/04_ARCHITECTURE_PLACEMENT_POLICY.md) | [04 対応表](04_REFERENCES.md) | CA / PP / CC / RC / CO |
| [Architecture Improvement Policy — 既存構造の改善方針](../policies/05_ARCHITECTURE_IMPROVEMENT_POLICY.md) | [05 対応表](05_REFERENCES.md) | PP / UT / RF / CC / CA |
| [Coding Policy — 実装時の判断基準](../policies/06_CODING_POLICY.md) | [06 対応表](06_REFERENCES.md) | RC / CC / PP / SW / SL |
| [Testing Policy — 動作の検証とテスト境界](../policies/07_TESTING_POLICY.md) | [07 対応表](07_REFERENCES.md) | UT / CA / SC / PS / CI |
| [Review Policy — 品質を高めるためのレビュー](../policies/08_REVIEW_POLICY.md) | [08 対応表](08_REFERENCES.md) | RL / RC / CC / CO / AG |
| [Branch Strategy Policy — 本線を中心とした開発・リリース管理](../policies/09_BRANCH_STRATEGY_POLICY.md) | [09 対応表](09_REFERENCES.md) | TB / TR / CI / FT / CA |
| [Development Process Policy — 開発活動の設計と継続的改善](../policies/10_DEVELOPMENT_PROCESS_POLICY.md) | [10 対応表](10_REFERENCES.md) | CO / AG / PP / AI / AB |
| [Professionalism Policy — プロフェッショナリズムと持続可能な開発](../policies/11_PROFESSIONALISM_POLICY.md) | [11 対応表](11_REFERENCES.md) | CO / AG / CA / PS |
| [AI Implementation Policy — AI による実装・レビューの行動基準](../policies/12_AI_IMPLEMENTATION_POLICY.md) | [12 対応表](12_REFERENCES.md) | PP / AI / AB / UT / RL |

## 00 Overview の位置づけ

README / Overview は体系の入口であり、独立した技術規則の出典ではない。個々の根拠は上記の対応表を原本とする。安全・明瞭・簡素の由来は 02、コミュニケーションは 01 を参照する。

## 共通出典一覧

- **RC**：[リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版）](https://www.oreilly.co.jp/books/9784873115658/)
- **CC**：[Clean Code（Robert C. Martin、日本語版2017）](https://www.kadokawa.co.jp/product/301710000205/)
- **CA**：[Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号）](https://www.books.or.jp/book-details/9784049012033)
- **PP**：[プリンシプル オブ プログラミング（上田勲、2016）](https://www.hanmoto.com/bd/isbn/9784798046143)
- **CO**：[Clean Coder（Robert C. Martin、日本語版2018）](https://www.books.or.jp/book-details/9784048930642)
- **UT**：[単体テストの考え方/使い方（Vladimir Khorikov、2022、日本語版）](https://book.mynavi.jp/ec/products/detail/id=134252)
- **AG**：[アジャイルソフトウェア開発宣言・背後にある原則（2001）](https://agilemanifesto.org/iso/ja/principles.html)
- **PS**：[Amy Edmondson, Psychological Safety and Learning Behavior in Work Teams (1999), pp.350–383](https://dash.harvard.edu/entities/publication/13a7b031-0fdd-45ec-a7e0-2b80e2bc679f)
- **RV**：[Google Engineering Practices — レビュー基準](https://google.github.io/eng-practices/review/reviewer/standard.html)
- **RL**：[Google Engineering Practices — レビュー観点](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- **RM**：[Google Engineering Practices — コメントの書き方](https://google.github.io/eng-practices/review/reviewer/comments.html)
- **RF**：[Martin Fowler — Refactoring 第2版・公式カタログ](https://refactoring.com/catalog/)
- **TB**：[AWS Prescriptive Guidance — Trunk branching strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/trunk-branching-strategy.html)
- **TR**：[AWS Prescriptive Guidance — Branches in a Trunk strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-trunk-strategy.html)
- **FT**：[Pete Hodgson — Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- **CI**：[Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- **AI**：[AWS — AI駆動開発ライフサイクル](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
- **AB**：[AWS — AI-DLC日本語版学習コース](https://aws.amazon.com/jp/blogs/news/aidlc-aws-skill-builder/)
- **SW**：[Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
- **SL**：[SwiftLint 公式ドキュメント・ルール一覧](https://realm.github.io/SwiftLint/index.html)
- **SC**：[The Swift Programming Language — Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- **SG**：[The Swift Programming Language — Language Guide](https://docs.swift.org/latest/documentation/the-swift-programming-language/)
