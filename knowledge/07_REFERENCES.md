# Testing Policy — 動作の検証とテスト境界 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/07_TESTING_POLICY.md) · [実践ガイド](../guidelines/07_TESTING_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–3 | テストの価値と持続可能な品質 | UT 1.2–1.4・4.1–4.4 | 根拠 | 退行への保護、リファクタリング耐性、速度、保守性を評価する。 |
| 1–3 | 古典学派、テスト単位をクラスに限定しない | UT 2.1–2.3・5.4 | 根拠 | テスト同士の独立性を重視する。 |
| 1–3 | 内部の協調オブジェクトを実装のまま使う | UT 2.2–2.3・5.3–5.4 | 根拠 | 非共有の内部依存をむやみに置き換えない。 |
| 1–3 | Mock / Stub / Spy / Fake を目的で選択 | UT 5.1・9.1–9.2 | 根拠 | 入力制御と外部への操作の検証を区別する。 |
| 1–3 | 外部境界・Router・Repository のテストダブル | UT 2.4・8.2・9.1 | 応用 | 統合テストでは管理下のプロセス外依存の実物利用も検討する。境界は独自設計。 |
| 1–3 | Mock のためだけに抽象化しない | UT 8.4・第11章 | 根拠 | 不要なインターフェースをテスト都合で増やさない。 |
| 1–3 | 観察可能な振る舞い、必要な順序・副作用 | UT 4.2・5.2–5.3・6.1–6.2 | 根拠 | 内部構成ではなく仕様上の結果を検証する。 |
| 1–3 | Presenter / 要件 Presenter の Outside-in と下位責務からの積み上げ | UT 7.1–7.4・8.1; CA 第28章 | 独自 | 書籍はこの具体的なテスト起点や実施順序を指定していない。 |
| 1–3 | 実環境検証を代替しない | UT 2.4・4.5・8.1–8.3 | 応用 | 単体と統合、実機・実接続の検証を区別する。 |
| 4–6 | テスト間の状態・保存領域を分離 | UT 2.1–2.3・3.3・10.3 | 根拠 | 共有状態と実行順依存を避ける。 |
| 4–6 | テスト名、期待値、仕様としての記述 | UT 3.1・3.4–3.6 | 根拠 | 条件、操作、結果が読み取れるようにする。 |
| 4–6 | Task 完了待ち、sleep 回避、キャンセル | SC Tasks / Cancellation; UT 4.2–4.3 | 応用 | Swiftでの実現方法と時間依存回避は独自の実装方針。 |
| 4–6 | 仮実装・擬似環境・実接続を区別する | UT 2.4・8.1–8.3 | 応用 | Working Skeleton の検証範囲を過大評価しない。 |
| 7–8 | カバレッジ至上主義を避ける | UT 1.3–1.4・7.3 | 根拠 | 重要な振る舞いと追加価値でテストを選ぶ。 |
| 7–8 | CIの配分、検証報告と育成 | UT 4.3–4.5; CI; PS 研究概要 | 応用 | 実行頻度、差分範囲、報告形式は組織固有。 |

## 出典一覧

- **UT**：[ 単体テストの考え方/使い方（Vladimir Khorikov、2022、日本語版） ](https://book.mynavi.jp/ec/products/detail/id=134252)
- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **SC**：[ The Swift Programming Language — Concurrency ](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- **PS**：[ Amy Edmondson, Psychological Safety and Learning Behavior in Work Teams (1999), pp.350–383 ](https://dash.harvard.edu/entities/publication/13a7b031-0fdd-45ec-a7e0-2b80e2bc679f)
- **CI**：[ Martin Fowler — Continuous Integration ](https://martinfowler.com/articles/continuousIntegration.html)

補足：4本の柱は書籍4.1–4.4に基づく評価観点。現行ポリシーへの追加を提案するもので、今回の出典整備だけで必須規則を増やすものではない。
