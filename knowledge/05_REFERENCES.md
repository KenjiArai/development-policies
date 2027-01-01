# Architecture Improvement Policy — 既存構造の改善方針 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/05_ARCHITECTURE_IMPROVEMENT_POLICY.md) · [実践ガイド](../guidelines/05_ARCHITECTURE_IMPROVEMENT_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–3 | 挙動を守り小さく改善する | RF カタログ; PP 5.5; UT 第7章 | 根拠 | 振る舞いを維持するリファクタリングと検証。 |
| 1–3 | 神クラスを責務で分ける | CA 第7章; CC 第10章; RF Extract Class | 応用 | ファイルの物理分割を責務分離の代わりにしない。 |
| 1–3 | 依存を利用側から解消し土台から改善する | CA 第11・17–18章; RF Move Function | 独自 | 既存構造に対する移行順序は独自の判断。 |
| 4–6 | 既存の仕組みを優先し費用とリスクを比較 | PP 2.1・2.3; UT 4.1–4.4; CA 第15・24章 | 応用 | 必要十分な改善で終了する。 |
| 4–6 | 変更後の振る舞いと回帰を検証する | UT 4.1–4.2・7.2; RF カタログ | 根拠 | 実装変更で仕様が破壊されないことを確認する。 |
| 4–6 | 技術的負債を PBI 管理する | AG 原則9・12; RV Standard | 独自 | 延期理由・影響・改善 PBI の形式は組織の運用。 |

## 出典一覧

- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **UT**：[ 単体テストの考え方/使い方（Vladimir Khorikov、2022、日本語版） ](https://book.mynavi.jp/ec/products/detail/id=134252)
- **RF**：[ Martin Fowler — Refactoring 第2版・公式カタログ ](https://refactoring.com/catalog/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- **RV**：[ Google Engineering Practices — レビュー基準 ](https://google.github.io/eng-practices/review/reviewer/standard.html)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
