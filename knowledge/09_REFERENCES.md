# Branch Strategy Policy — 本線を中心とした開発・リリース管理 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/09_BRANCH_STRATEGY_POLICY.md) · [実践ガイド](../guidelines/09_BRANCH_STRATEGY_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–2 | main 一本化・短期ブランチ | TB; TR; CI | 根拠 | 小さな変更を頻繁に本線へ統合する。 |
| 1–2 | release / hotfix / epic の限定利用 | TR; TB | 応用 | ブランチ名と運用の制約はプロジェクト固有。 |
| 3 | 統合時期と公開時期の分離 | FT Release Toggles | 根拠 | 未公開機能を本線に統合できるようにする。 |
| 3 | 機能適用バージョン・予約値・個人設定 | FT Release / Ops Toggles | 独自 | 具体的なバージョン方式や停止値は独自の検討案。 |
| 3–4 | Working Skeleton と Domain / Data の本線一元化 | AB Walking Skeleton; CA 第13–14章 | 独自 | LiVIPER の分業・配置を適用する運用。 |
| 4–5 | 競合を意図を理解する担当と解消・緊急修正の還流 | CI; TR; AG 原則4・6 | 応用 | 責任範囲と成果物の追跡手順は独自。 |
| 6–8 | 統合時の自動検証と品質後退防止 | CI; UT 4.1–4.5 | 応用 | Lint例外、baseline、実行タイミングは独自。 |
| 6–8 | 段階的移行と効果測定 | AG 原則12; TB | 応用 | 統合頻度・失敗・待ち時間の観測を組織に適用する。 |

## 出典一覧

- **TB**：[ AWS Prescriptive Guidance — Trunk branching strategy ](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/trunk-branching-strategy.html)
- **TR**：[ AWS Prescriptive Guidance — Branches in a Trunk strategy ](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-trunk-strategy.html)
- **CI**：[ Martin Fowler — Continuous Integration ](https://martinfowler.com/articles/continuousIntegration.html)
- **FT**：[ Pete Hodgson — Feature Toggles ](https://martinfowler.com/articles/feature-toggles.html)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **AB**：[ AWS — AI-DLC日本語版学習コース ](https://aws.amazon.com/jp/blogs/news/aidlc-aws-skill-builder/)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- **UT**：[ 単体テストの考え方/使い方（Vladimir Khorikov、2022、日本語版） ](https://book.mynavi.jp/ec/products/detail/id=134252)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
