# 実践ガイド — ケーススタディ一覧

既存の判断基準を具体的な作業に適用するための入口。各事例は仮想事例で、確定した業務要件や新たな規則ではない。

| 分野 | ケース |
|---|---|
| 01 Communication Policy | [01-01 APIの仕様変更が事前に共有されなかった](01_COMMUNICATION_POLICY.md#case-01-01) / [01-02 設計相談で初学者が発言しなくなった](01_COMMUNICATION_POLICY.md#case-01-02) / [01-03 実装方法について意見が分かれた](01_COMMUNICATION_POLICY.md#case-01-03) |
| 02 Engineering Principles | [02-01 一度しか使わない検索機能に汎用フレームワークを提案された](02_ENGINEERING_PRINCIPLES.md#case-02-01) / [02-02 会員価格と従業員価格がたまたま同じ割引率になった](02_ENGINEERING_PRINCIPLES.md#case-02-02) |
| 03 Architecture Rules | [03-01 配送先変更をScenePresenterと要件Presenterへ組み立てる](03_ARCHITECTURE_RULES.md#case-03-01) / [03-02 バーコード読み取りSDKの生存期間を設計する](03_ARCHITECTURE_RULES.md#case-03-02) |
| 04 Architecture Placement Policy | [04-01 お気に入り一覧と検索結果の共通処理を配置する](04_ARCHITECTURE_PLACEMENT_POLICY.md#case-04-01) / [04-02 入力途中の見積もりを複数画面で共有する](04_ARCHITECTURE_PLACEMENT_POLICY.md#case-04-02) |
| 05 Architecture Improvement Policy | [05-01 巨大な通知管理クラスから利用側を段階移行する](05_ARCHITECTURE_IMPROVEMENT_POLICY.md#case-05-01) / [05-02 画面全体の刷新要求を受けたが、改修範囲が大きすぎる](05_ARCHITECTURE_IMPROVEMENT_POLICY.md#case-05-02) |
| 06 Coding Policy | [06-01 検索結果の更新で古い応答が新しい画面を上書きする](06_CODING_POLICY.md#case-06-01) / [06-02 予約結果の正常値と業務エラーを一つのOptionalにしない](06_CODING_POLICY.md#case-06-02) / [06-03 取得と更新が同じメソッドに隠れている](06_CODING_POLICY.md#case-06-03) |
| 07 Testing Policy | [07-01 クーポン適用のPresenterTestを古典学派で作る](07_TESTING_POLICY.md#case-07-01) / [07-02 非同期の応答順を制御して回帰を検出する](07_TESTING_POLICY.md#case-07-02) / [07-03 キャッシュ付き商品取得のテストを重複させない](07_TESTING_POLICY.md#case-07-03) / [07-04 外部サービスの異常応答を擬似サーバで再現する](07_TESTING_POLICY.md#case-07-04) |
| 08 Review Policy | [08-01 既存規約にない命名をレビューする](08_REVIEW_POLICY.md#case-08-01) / [08-02 差分が小さいのに広範な回帰が起きるPRをレビューする](08_REVIEW_POLICY.md#case-08-02) |
| 09 Branch Strategy Policy | [09-01 公開延期になった電子領収書機能を本線に残す](09_BRANCH_STRATEGY_POLICY.md#case-09-01) / [09-02 互いに独立したPRが本線で意味的な競合を起こす](09_BRANCH_STRATEGY_POLICY.md#case-09-02) |
| 10 Development Process Policy | [10-01 住所変更機能のWorking Skeletonから分業する](10_DEVELOPMENT_PROCESS_POLICY.md#case-10-01) / [10-02 日本語で提示した処理から不足要件を洗い出す](10_DEVELOPMENT_PROCESS_POLICY.md#case-10-02) / [10-03 試作から要求を具体化](10_DEVELOPMENT_PROCESS_POLICY.md#case-10-03) |
| 11 Professionalism Policy | [11-01 納期の確約を求められたが外部依存が未確定](11_PROFESSIONALISM_POLICY.md#case-11-01) / [11-02 一人の熟練者だけがリリース前チェックをできる](11_PROFESSIONALISM_POLICY.md#case-11-02) |
| 12 AI Implementation Policy | [12-01 AIが外部SDKのレスポンス型をDomainに持ち込んだ](12_AI_IMPLEMENTATION_POLICY.md#case-12-01) / [12-02 AIの静的解析修正で必要な後続処理が失われた](12_AI_IMPLEMENTATION_POLICY.md#case-12-02) / [12-03 AIに複数の独立した作業を依頼すると共通契約が競合した](12_AI_IMPLEMENTATION_POLICY.md#case-12-03) / [12-04 人間による調整](12_AI_IMPLEMENTATION_POLICY.md#case-12-04) |

## 分野横断の学習ルート（例）

配送先変更： [構造設計](03_ARCHITECTURE_RULES.md#case-03-01) → [分業・Skeleton](10_DEVELOPMENT_PROCESS_POLICY.md#case-10-01) → [テスト境界の考え方](07_TESTING_POLICY.md#case-07-01) → [統合・公開の考え方](09_BRANCH_STRATEGY_POLICY.md#case-09-01)。後半2件は異なる題材から判断の共通性を学ぶ。

検索の応答競合： [実装方法](06_CODING_POLICY.md#case-06-01) → [非同期テスト](07_TESTING_POLICY.md#case-07-02)。

[学習段階別の全体マップ](../education/LEARNING_PATH.md) ／ [出典一覧](../knowledge/REFERENCES.md)
