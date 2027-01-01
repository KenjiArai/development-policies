# Engineering Principles — 設計判断の基本思想 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../principles/02_ENGINEERING_PRINCIPLES.md) · [実践ガイド](../guidelines/02_ENGINEERING_PRINCIPLES.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–3 | 安全・明瞭・簡素を三原則とする | RC 第1章; PP 2.1–2.3; AG 原則9・10; PS 研究概要 | 独自 | 複数の考え方を統合した独自の三原則。心理的安全性も含む。 |
| 1–3 | 要求と費用対効果を優先する | CA 第1–2・15章; PP 1.1; AG 原則1・10 | 応用 | 技術採用自体ではなく、要求と総負担で評価する。 |
| 4–5 | SRP・OCP・LSP・ISP・DIP | CA 第7–11章 | 根拠 | 各設計原則を判断軸とする。具体的な配置は別途定義する。 |
| 4–5 | DRY、KISS、YAGNI、SLAP | PP 2.1–2.5; CC 第3章 | 根拠 | 重複と抽象度、必要十分な構造を判断する。 |
| 4–5 | 偶然似ているコードを共通化しない | PP 2.2; CA 第13章 | 応用 | 同じ知識や変更理由であるかを先に確認する。 |
| 6・8 | 段階的育成と知見の仕組み化 | CO 第6・14章; AG 原則12 | 応用 | 個人の学習を組織の改善に還元する仕組みは独自。 |
| 6・8 | 仕組み自体も評価する | PP 2.1・2.3; AG 原則12 | 応用 | 規則やツールの費用対効果を定期的に見直す。 |

## 出典一覧

- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- **PS**：[ Amy Edmondson, Psychological Safety and Learning Behavior in Work Teams (1999), pp.350–383 ](https://dash.harvard.edu/entities/publication/13a7b031-0fdd-45ec-a7e0-2b80e2bc679f)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **CO**：[ Clean Coder（Robert C. Martin、日本語版2018） ](https://www.books.or.jp/book-details/9784048930642)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
