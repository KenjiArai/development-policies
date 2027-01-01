# Architecture Rules — 構造と責務 — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/03_ARCHITECTURE_RULES.md) · [実践ガイド](../guidelines/03_ARCHITECTURE_RULES.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–2 | Domain を UI・OS・SDK・DB に依存させない | CA 第11・17・19–22・30–32章 | 根拠 | 依存方向と業務ルールの独立性を保つ。 |
| 1–2 | View・Presenter・Router の責務を分ける | CA 第22–23章 | 応用 | 書籍の Presenter と LiVIPER の Presenter は同一の責務ではない。 |
| 1–2 | Entity と UseCase を分ける | CA 第20・22章; PP 3.7 | 応用 | データ固有の判断と業務の振る舞いを分離する。 |
| 2.1 | 要件 Presenter と ScenePresenter | CA 第7・19章; PP 2.5・3.16 | 独自 | 要件内フローを局所化する LiVIPER 固有の構成。 |
| 3–6 | 1 挙動 1 UseCase、Input は同期、Output は通知 | CA 第7・20–23章; SW 基本方針 | 独自 | 構成・同期性・命名はプロジェクトの設計契約。 |
| 3–6 | SDK 型やエラーを Wrapper に閉じる | CA 第17–18・22・30–32章; CC 第8章 | 応用 | 境界で外部技術の詳細を隔離する。 |
| 7–8 | 生成時 DI・Assembler・Scope | CA 第11・26章; CC 第11章; PP 6.2 | 応用 | 生成と利用を分ける。具体的な保持範囲・排他は独自。 |
| 7–8 | 継承より合成を優先する | CA 第5・9・11章; SG Structures and Classes / Inheritance | 応用 | 変更影響や契約の維持を基準に選択する。 |
| 7–8 | 共有 SDK 実体・役割新設の承認・研究案 | CA 第17・24章 | 独自 | 所有関係や承認手続きはモバイル固有・組織固有。 |

## 出典一覧

- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **SW**：[ Swift API Design Guidelines ](https://www.swift.org/documentation/api-design-guidelines/)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **SG**：[ The Swift Programming Language — Language Guide ](https://docs.swift.org/latest/documentation/the-swift-programming-language/)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
