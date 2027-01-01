# Development Policies — Overview

Version: 0.14 / Draft

## 1. 目的と位置づけ

本ポリシー体系は、技術的品質と、人が安心して協働し継続的に価値を提供できる開発環境の双方を実現するための共通方針である。特定のライブラリやフレームワークの導入を前提としない。

VIPER の役割分担、Clean Architecture の境界と依存方向、SOLID の考え方を土台とする。ただし、それらの形式を完全に再現することを目的とせず、実際の要求と変更理由に応じて適用する。

重視する品質は、安全（Safety）、明瞭（Clarity）、簡素（Simplicity）である。判断に迷った場合は、既存仕様を守り、意図が読み取れ、不要な仕組みを増やさない構成を優先する。

責務分離や設計パターンは目的ではなく、安全・明瞭・簡素の実現手段である。簡素さは構成要素の数だけではなく、全体の理解・変更・検証・運用の負担で評価する。これらを実現する仕組み自体も安全・明瞭・簡素であることを求める（[Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) 8.8）。

本資料は、個人の能力や注意力だけに依存せず、安全・明瞭・簡素を継続的に実現する仕組みを整えることも目的とする。初学者は既存の実装方針を理解して追従できる能力を身につけ、習熟度と役割に応じてポリシー・原則の理解、設計判断、指導、仕組みの改善へ進む。共通の育成・判断範囲は [Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) に定め、各文書で具体化する。

### 1.1 三原則の二つの側面

安全・明瞭・簡素は共通理念であり、技術的側面と人的・組織的側面を区別して定義する。双方を満たすことを目指し、一方の正当性によって他方の問題を正当化しない。

| 原則 | 技術的側面 | 人的・組織的側面 |
|---|---|---|
| 安全（Safety） | 既存仕様、堅牢性、変更影響、検証可能性 | 心理的安全性、相互尊重、相談・異論・失敗報告の保護 |
| 明瞭（Clarity） | 責務、契約、依存、命名、処理意図 | 目的、責任、権限、判断根拠、意思疎通 |
| 簡素（Simplicity） | 必要十分な構造と実装、全体の理解・変更・検証負担 | 不要な調整・承認・対立、属人的負担の削減 |

人的・組織的側面の行動原則は [Communication Policy](principles/01_COMMUNICATION_POLICY.md)、技術的側面の判断原則は [Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) を原本とする。両文書は理念上同列であり、人との協働を開発活動の前提として Communication Policy を先に配置する。

技術に対する厳密さと、人に対する敬意を両立する。心理的安全性は必要な品質指摘を控えることではない。個人の能力や忍耐に頼らず、自律的に判断できる仕組みを整える。

### 1.2 アジャイルの思想

[アジャイルソフトウェア開発宣言](https://agilemanifesto.org/iso/ja/manifesto.html) および [アジャイル宣言の背後にある原則](https://agilemanifesto.org/iso/ja/principles.html) を体系全体の参考思想とする。以下は宣言を本体系へ適用する独自の方針であり、原文の転載や特定の開発手法の採用を意味しない。

| 重視する価値（要約） | 本体系への適用 |
|---|---|
| 人と対話を手順・道具より重視 | 相互尊重、信頼、心理的安全性 |
| 動作する成果を文書量より重視 | Working Skeleton、動作検証、価値提供 |
| 顧客と協力することを契約交渉より重視 | 要求の本質、責務・権限の合意、協働 |
| 変化への適応を計画の固定化より重視 | 変更容易性、継続的統合、公開制御 |

手順・道具・文書・契約・計画にも価値がある。必要十分な手段として用い、目的化しない。顧客価値を早期かつ継続的に届け、事業側との連携、判断に必要な環境と支援、持続可能なペース、技術的品質、不要な作業の削減、自己組織化、定期的な振り返りを重視する。自律性は判断の丸投げではない。スクラム等の特定手法を必須としない。

### 1.3 共通の評価観点

新しい仕組み・方針・変更について、関係する観点を確認する。全項目の記録を一律に要求しない。

- 技術的安全性：仕様、品質、変更リスク、検証可能性を守れるか。
- 技術的明瞭性：構造、責務、意図を説明できるか。
- 技術的簡素性：理解・変更・検証・運用の総負担を減らせるか。
- 人的安全性：質問・異論・失敗報告が不利益なく行え、相互尊重が保たれるか。
- 人的・組織的明瞭性：目的、責任、権限、判断基準が共有されているか。
- 人的・組織的簡素性：不要な調整、承認、属人性や人的負担を減らせるか。

ポリシー自体にも三原則を適用する。人を裁くために用いず、目的・適用条件・強制力・例外を明確にし、重複と過剰な運用負担を避ける。

## 2. 全体構成

アーキテクチャ上の層と、Epic・一貫した機能による分類を組み合わせる。

| 層 | 主な役割 | 構成要素 |
|---|---|---|
| Application（Presentation） | ユーザー操作、画面状態、処理フロー、UI 境界 | View、Presenter、Interactor、Router、Presentation Adapter、FlowPresenter |
| Domain | 要求仕様として意味のある挙動・判断、内部モデル、必要な外部能力の契約 | UseCase、Entity、Repository / Service の契約など |
| Data / Infrastructure | データ管理、外部機能の実現、OS・SDK・API との接続 | Repository 実装、Service 実装、Wrapper、Mapper |

本資料では Application を画面・アプリケーション制御側の分類名として使用する。一般的な Clean Architecture の Application Layer と厳密に同義ではない。実際のモジュール名はプロジェクトに合わせる。Infrastructure を独立した物理モジュールとすることは必須ではない。

```mermaid
flowchart TD
    V[View] -->|Input| P[Presenter]
    P -->|Output| V
    P --> U[UseCase]
    P --> R[Router]
    U --> C[Repository / Service contract]
    D[Data implementation] -.->|implements| C
    D --> W[Wrapper if needed]
    W --> E[OS / SDK / API]
```

図は主な処理・契約の関係を表す。実行時の呼び出し方向とソースコード上の依存方向は区別する。Router が Wrapper を直接利用する場合や、Service が外部機能を直接実装する場合もある。

## 3. 設計上の特徴

- UseCase は原則として 1 挙動 1 クラス（値型を含む）とし、要求の意味と変更理由で分ける。
- Presenter は画面の処理フローを組み立てる。画面固有の都合を Domain に持ち込まない。
- Service は外部能力、Repository はデータ管理、Wrapper は外部技術との接点を表す。すべてを必須の中継層としない。
- Protocol / Interface は、公開範囲の限定、契約の明示、実装技術への依存の抑制など、目的に応じて利用する。
- 共有状態は必要な Scope で管理する。不要な Global Singleton を設けない。View と Service が共有する外部依存も Assembler で構成する。
- LighthouseVIPER の定義済みの構成要素を優先し、新しい役割を安易に増設しない。
- テストでは原則として内部の実装を利用し、外部境界を制御する。個別責務の動作を確認した上で Presenter の動作を確認する。

## 4. プラットフォームとの対応

| 設計概念 | Swift / iOS | Kotlin / Android | Web / TypeScript |
|---|---|---|---|
| 非同期処理 | async / await | suspend | async / await |
| 完了ハンドル | Task | Job / Deferred | Promise |
| Output の観測 | Combine、AsyncStream 等 | Flow 等 | 状態購読・UI の状態機構等 |
| UI 実行環境 | MainActor | Main Dispatcher | ブラウザの UI イベントループ |
| 依存の結線 | 手書き Assembler 等 | Constructor Injection / Hilt 等 | Composition Root 等 |

各言語の仕組みは等価な API ではない。キャンセル、実行コンテキスト、エラー伝播、Lifetime の違いを考慮し、設計意図を揃える。

## 5. 文書の参照順と使い分け

### 5.1 文書の役割

| 配置 | 役割 | 参照する時 |
|---|---|---|
| `principles/` | 人的・技術的な基本原則 | 初めての参画、判断に迷う時 |
| `policies/` | 目的・判断基準・契約・適用条件・例外 | 対象の作業を行う時 |
| `guidelines/` | 具体的な実践方法、参照順、手順例・テンプレート | 実際の作業を進める時 |
| `knowledge/` | 比較例、解説、教材、SwiftLint実践ガイド | 理解・学習・改善案の検討時 |
| `education/` | 学習段階ごとの参照ルート・到達確認 | 学習計画や育成、次の課題の判断時 |
| `ai/` | 作業に応じた参照順・検証・報告の入口 | AIに作業を依頼する時 |

Principles と Policies を原則・判断基準・適用条件・例外の原本とする。Guidelines は実践方法を扱い、判断基準の別原本を作らない。教材の比較例はその前提での選択肢であり、新たな必須ルールではない。元の文書における推奨・必須・研究案の区別を維持する。現プロジェクトの合意済み規約との差異は報告し、勝手に置き換えない。

### 5.2 分野別の参照先

ファイル名の先頭番号は初めて読む際の推奨順序を表す。00 で共通理念を把握し、01 で協働の前提、02 で技術的な基本思想を理解する。03〜05 は構造・配置・改善、06〜08 は実装・検証・レビュー、09〜12 は統合・開発プロセス・専門性・AI 作業を扱う。必要な文書のみ参照し、番号は規則の優先度や毎回の必須読込順を表すものではない。

| 文書 | 参照する場面 |
|---|---|
| 00 Overview（本書） | 初めて参照するとき、全体像を確認するとき |
| 01 [Communication Policy](principles/01_COMMUNICATION_POLICY.md) / [実践ガイド](guidelines/01_COMMUNICATION_POLICY.md) | 協働、対話、心理的安全性、相互理解、原則と合意形成 |
| 02 [Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) / [実践ガイド](guidelines/02_ENGINEERING_PRINCIPLES.md) | 設計判断に迷ったとき、費用対効果を判断するとき |
| 03 [Architecture Rules](policies/03_ARCHITECTURE_RULES.md) / [実践ガイド](guidelines/03_ARCHITECTURE_RULES.md) | 責務、依存方向、契約、Scope を設計するとき |
| 04 [Architecture Placement Policy](policies/04_ARCHITECTURE_PLACEMENT_POLICY.md) / [実践ガイド](guidelines/04_ARCHITECTURE_PLACEMENT_POLICY.md) | 新規処理の配置、既存責務の利用・変更・新設を判断するとき |
| 05 [Architecture Improvement Policy](policies/05_ARCHITECTURE_IMPROVEMENT_POLICY.md) / [実践ガイド](guidelines/05_ARCHITECTURE_IMPROVEMENT_POLICY.md) | 既存アーキテクチャを改善・移行するとき |
| 06 [Coding Policy](policies/06_CODING_POLICY.md) / [実践ガイド](guidelines/06_CODING_POLICY.md) | 具体的なコードの実装、静的解析の警告への対応を判断するとき |
| 07 [Testing Policy](policies/07_TESTING_POLICY.md) / [実践ガイド](guidelines/07_TESTING_POLICY.md) | テスト対象、境界、動作パターンを設計するとき |
| 08 [Review Policy](policies/08_REVIEW_POLICY.md) / [実践ガイド](guidelines/08_REVIEW_POLICY.md) | 設計・コード・変更差分を評価するとき |
| 09 [Branch Strategy Policy](policies/09_BRANCH_STRATEGY_POLICY.md) / [実践ガイド](guidelines/09_BRANCH_STRATEGY_POLICY.md) | 本線への統合、公開制御、分業、CI/CD の運用を判断するとき |
| 10 [Development Process Policy](policies/10_DEVELOPMENT_PROCESS_POLICY.md) / [実践ガイド](guidelines/10_DEVELOPMENT_PROCESS_POLICY.md) | 要求整理・形成、Working Skeleton、分業、AI-DLC、日本語による実装定義、設計履歴、開発プロセス改善を判断するとき |
| 11 [Professionalism Policy](policies/11_PROFESSIONALISM_POLICY.md) / [実践ガイド](guidelines/11_PROFESSIONALISM_POLICY.md) | 品質への責任、育成、顧客との協働、責務・権限、改善環境を判断するとき |
| 12 [AI Implementation Policy](policies/12_AI_IMPLEMENTATION_POLICY.md) / [実践ガイド](guidelines/12_AI_IMPLEMENTATION_POLICY.md) | AI の事前条件・不変条件・事後条件、依存構成、未承認の構造追加の制限、日本語定義からの実装、外部依存の技術判断、自己レビュー・検証報告を判断するとき |

技術ポリシーは 03〜07・09、人的・組織ポリシーは 11、双方にまたがる実践ポリシーは 08・10・12 とする。01・02 はそれぞれの基本原則であり、分類は適用範囲を排他的に制限するものではない。

日本語で処理の意図・手順を定義する場合は [Development Process Policy](policies/10_DEVELOPMENT_PROCESS_POLICY.md) 7.5 を参照する。AI による実装・外部依存の技術判断と検証は [AI Implementation Policy](policies/12_AI_IMPLEMENTATION_POLICY.md) 5.1・5.2、コードの品質とレビューは 06・08 に従う。設計提示の案内と要件漏れの確認は 12 の 5.3 を参照する。

静的解析の警告への対応は [Coding Policy](policies/06_CODING_POLICY.md) 11.2 を原本とし、レビューは 08 の 6.1、AI の実装・自己レビューは 12 の 5.4、統合時の品質管理は 09 の 6.2 を参照する。具体的な SwiftLint の事例は [SwiftLint 実践ガイド](knowledge/swiftlint-design-guide.md) を参照する。

重要な処理フローは、モジュール構成と Assembler の結線を先に定義し、シーケンス図で構成要素間の動的な振る舞いと必要な公開契約を設計し、Working Skeleton で確認する。設計図の選択と先行設計は [Development Process Policy](policies/10_DEVELOPMENT_PROCESS_POLICY.md) 3.1 を参照する。

要求が不確実な場合の試作とフィードバックは [Development Process Policy 2.3](policies/10_DEVELOPMENT_PROCESS_POLICY.md#s-2-3)、意見の相違における合意形成は [Communication Policy 2.1](principles/01_COMMUNICATION_POLICY.md#s-2-1)、人間による調整の変更管理は [Development Process Policy 8](policies/10_DEVELOPMENT_PROCESS_POLICY.md#s-8) と [AI Implementation Policy 5.6](policies/12_AI_IMPLEMENTATION_POLICY.md#s-5-6) を参照する。

### 5.3 目的・学習段階別の入口

- [学習段階別参照マップ](education/LEARNING_PATH.md)：分野ごとの到達目標と学習ルート。
- [全ポリシーの出典対応表](knowledge/REFERENCES.md)：方針の根拠と独自の適用を区別する。
- [AI 作業ナビ](ai/WORKFLOW.md)：作業別の参照順と検証。
- [SwiftLint 実践ガイド](knowledge/swiftlint-design-guide.md)：具体的な改善例。
- [体系の管理・更新方針](MAINTENANCE.md)：原則・規則・教材の配置と更新。

00 は学習段階に関係なく全員が共有する全体方針とし、特定の学習段階やガイドラインの配下には置かない。担当作業の必須条件は学習段階にかかわらず適用する。

### 5.4 ポリシー・Skill の総合的かつ適切な適用

ポリシーの参照・適用は、追加・更新時期、直近の会話での言及頻度、記述量ではなく、対象の目的、要求、変更範囲、リスク、費用対効果に基づいて判断する。すべてを均等に参照する必要はない。安全・明瞭・簡素と関連する原則を総合的に評価し、個別方針を過不足なく適用する。

新しい方針の追加は、明示的な改訂・廃止を伴わない限り、既存方針の無効化や優先順位の変更を意味しない。必須事項・推奨事項・選択肢・例示を区別し、推奨や例示を無条件の必須事項として扱わない。Skill と Template は原本を実践するための手段であり、適用条件・要求・責務・承認範囲を独自に拡大しない。

必須の安全条件、セキュリティ、既存の公開契約、合意済みの要求・制約は、簡素化や総合的判断を理由に省略しない。矛盾が解消できない場合は根拠と影響を示して判断を求める。技術的な適用判断は [Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) 6.2、AI の実行規則は [AI Implementation Policy](policies/12_AI_IMPLEMENTATION_POLICY.md) 1.3、評価は [Review Policy](policies/08_REVIEW_POLICY.md) 3.3 に従う。

## 6. 適用と更新

本資料は人間と AI が共通の判断基準を参照するための原本である。Skill は必要な文書を参照する作業単位の入口として利用できる。全資料を毎回読み込ませることや、同じ規則を複数の Skill へ転記することを前提としない。

既存プロジェクトに一括適用する必要はない。変更対象に応じて必要な文書を参照し、既存仕様・公開契約・適用範囲を確認する。既存のプロジェクト固有ルールと矛盾する場合は、勝手に置き換えず判断を求める。

AI の作業は事前条件・不変条件・事後条件を確認し、自己レビューと必要な承認を区別する。ポリシーと既存実装に差異がある場合は実際の構成を作業上の基準とし、差異を報告して合意なく全体改修しない。

各文書は現時点の方針を整理した初稿である。原則、推奨、選択肢を区別し、実際の課題に応じて見直す。例示したコードは概念例であり、特定の SDK バージョンでの動作を保証しない。

