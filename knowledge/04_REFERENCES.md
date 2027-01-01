# Architecture Placement Policy — 何をどこに実装するか — 出典対応表

2026-12-14 / Draft

対象：[判断基準](../policies/04_ARCHITECTURE_PLACEMENT_POLICY.md) · [実践ガイド](../guidelines/04_ARCHITECTURE_PLACEMENT_POLICY.md)

分類：根拠＝外部資料の考え方と直接対応するもの、応用＝原則を本プロジェクトに具体化したもの、独自＝プロジェクト固有の規則・設計・運用（参考資料があっても直接の規定ではない）。

書籍は公開目次・紹介で章節を確認した参照候補を含む。本文全体・頁番号は未照合であり、逐語引用や厳密な出典証明ではない。Web資料は該当見出し・内容を参照する。

| ポリシー項番 | 判断基準 | 出典・参照箇所 | 関係 | 解釈・適用範囲 |
|---|---|---|---|---|
| 1–2 | 既存責務の利用・変更・新設を選ぶ | CA 第7–8・13章; PP 2.2・2.3 | 応用 | 変更理由・要求の同一性で判断する。 |
| 3–4 | 業務判断を Entity、業務挙動を UseCase に置く | CA 第20・22章; PP 3.7 | 応用 | LiVIPER の配置規約は独自の具体化。 |
| 3–4 | 外部境界・UI操作・生成を分離する | CA 第17・22–23・26・30–32章 | 応用 | Repository / Service / Wrapper / Router / Assembler は独自の役割名。 |
| 3–4 | 機械的な補助処理に UseCase を増設しない | PP 2.1・2.3; CC 第3章 | 応用 | 意味と必要性で分離する。 |
| 3–4 | 状態の配置を意味と共有範囲で選ぶ | RC 9.2; PP 3.13–3.16 | 応用 | ViewState・Flow・Repository の具体的な選択は独自。 |
| 5–6 | レイヤーと Epic の二軸で分割 | CA 第12–14・21・25章 | 独自 | コンポーネント原則を参考にしたプロジェクト構成。 |
| 5–6 | 実装前に契約・検証条件を共有する | PP 6.2; CO 第7章; AG 原則6・10 | 応用 | 必要な情報のみを先行共有する。 |

## 出典一覧

- **CA**：[ Clean Architecture（Robert C. Martin、日本語版2026の書誌・章番号） ](https://www.books.or.jp/book-details/9784049012033)
- **PP**：[ プリンシプル オブ プログラミング（上田勲、2016） ](https://www.hanmoto.com/bd/isbn/9784798046143)
- **CC**：[ Clean Code（Robert C. Martin、日本語版2017） ](https://www.kadokawa.co.jp/product/301710000205/)
- **RC**：[ リーダブルコード（Dustin Boswell / Trevor Foucher、2012、日本語版） ](https://www.oreilly.co.jp/books/9784873115658/)
- **CO**：[ Clean Coder（Robert C. Martin、日本語版2018） ](https://www.books.or.jp/book-details/9784048930642)
- **AG**：[ アジャイルソフトウェア開発宣言・背後にある原則（2001） ](https://agilemanifesto.org/iso/ja/principles.html)
- AG 補足：[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html)
- PP 補足：[詳細目次の補助資料（非公式）](https://doc.dev1x.org/book/128/)
