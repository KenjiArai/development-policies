# Coding Policy — 実装時の判断基準 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/06_CODING_POLICY.md) · [実践ガイド](../guidelines/06_CODING_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–2 | 概要から詳細へ文章のように書く | RC 第10–12章; CC 第3章; PP 2.5 | 応用 | 抽象度を揃え、意味のある関数に分ける。 |
| 1–2 | 名前で目的を説明する | RC 第2–3章; CC 第2章; SW 基本方針 | 根拠 | 読み手が名前から挙動を理解できるようにする。 |
| 1–2 | Input のイベント名・UseCase.execute・取得動詞 | SW Naming; RC 第2–3章 | 独自 | 具体的な命名語彙は LiVIPER の規約。 |
| 3–4 | 1項目1行、末尾カンマ | RC 第4章; CC 第5章; SL trailing_comma | 応用 | 視認性と差分局所化を狙う独自の組み合わせ。適用構文は環境依存。 |
| 3–4 | 前提条件と実行条件、guard の中断範囲 | RC 第7–8章; PP 3.5・6.2; RF Replace Nested Conditional with Guard Clauses | 独自 | guard/if の意味の使い分けは言語仕様ではなくプロジェクト判断。 |
| 3–4 | notifyIfNeeded 等の条件付き命名 | RC 第2–3章; CC 第2–3章 | 応用 | 条件を隠しても意図を隠さない。 |
| 5–7 | 関数に一つの意味、状態と型の安全性 | CC 第3・6章; RC 第9–11章; PP 6.2 | 応用 | 不変条件、スコープ、不要な状態の削減に結びつける。 |
| 5–7 | 抽象化・共通化を変更理由で判断する | PP 2.1–2.3; CA 第7・13章 | 応用 | 偶然の重複と共通の知識を区別する。 |
| 8–10 | 非同期の完了・キャンセル・競合を管理 | SC Tasks / Cancellation / Actors; CC 第13章 | 応用 | Swift固有のAPIとプロジェクトの所有規則を区別する。 |
| 8–10 | 正常系とエラー・副作用を区別する | CC 第3・7章; PP 6.2; SG Error Handling | 応用 | 公開契約で表し、握り潰さない。 |
| 8–10 | コメントは背景・制約を補う | RC 第5–6章; CC 第4章 | 根拠 | コードから読み取れない情報を説明する。 |
| 8–10 | ログで秘密情報を漏らさない | 独自 | 独自 | セキュリティ上の必須条件。対象システムの機密・ログ規約も参照する。 |
| 11 | 警告をきっかけに根本原因を見直す | RF カタログ; PP 2.1・2.5; SL Configuration / Rules | 応用 | Lint が設計の妥当性を判定するわけではない。 |
| 11.2 | warning 保留、error 局所 disable、PBI | SL Disable rules in code; RV Standard | 独自 | 具体的な承認・例外・再検証はプロジェクトの運用。 |

## 出典一覧

- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **SW**：[ Swift API Design Guidelines ](https://www.swift.org/documentation/api-design-guidelines/)
- **SL**：[ SwiftLint 公式ドキュメント・ルール一覧 ](https://realm.github.io/SwiftLint/index.html)
- **RF**：[ Martin Fowler — Refactoring 第2版・公式カタログ ](https://refactoring.com/catalog/)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **SC**：[ The Swift Programming Language — Concurrency ](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- **SG**：[ The Swift Programming Language — Language Guide ](https://docs.swift.org/latest/documentation/the-swift-programming-language/)
- **RV**：[ Google Engineering Practices — レビュー基準 ](https://google.github.io/eng-practices/review/reviewer/standard.html)
- SL 補足：[Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
