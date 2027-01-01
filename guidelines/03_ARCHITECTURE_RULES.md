# Architecture Rules — 実践ガイド

原本：[判断基準](../policies/03_ARCHITECTURE_RULES.md)。この文書は実践時の参照順・記入例を示す。独立した規則・例外の承認基準ではない。

## 作業別の参照ルート

| 作業 | 実践方法（例） | 判断基準 |
|---|---|---|
| Sceneを組み立てる | 対象機能を特定し、構成要素の責務表を使って必要な要素を選ぶ。 | [§2](../policies/03_ARCHITECTURE_RULES.md#s-2) |
| 要件内のフローを設計する | 画面固有制御と独立する業務処理、要件内の制御を識別し、戻り値とエラーを確認する。 | [§2.1](../policies/03_ARCHITECTURE_RULES.md#s-2-1) |
| 外部依存・共有状態を結線する | 共有対象と生存期間を確認して Assembler の生成・注入箇所を決める。 | [§7](../policies/03_ARCHITECTURE_RULES.md#s-7) |

## 実践・学習資料

- [比較例・関連原則](../knowledge/03_EXAMPLES.md)
- [理論的根拠・出典対応表](../knowledge/03_REFERENCES.md)
- [学習段階別参照マップ](../education/LEARNING_PATH.md)
- [外部 UI の研究ノート（未確定）](../knowledge/03_RESEARCH.md)

<a id="g-folder"></a>
## フォルダ構成例

```text
Application/
  Authentication/
    Login/       # View / Presenter / Router / Assembler 等を同じ Scene に配置
  Order/
Domain/
  Authentication/
  Order/
Data/
  Authentication/
  Order/
```

## ケーススタディ — ポリシーを実際の作業に適用する

以下は教材用に設定した仮想事例であり、実案件の確定仕様や追加の規則ではない。既存の判断基準を適用する過程を示す。Swiftコードは依存型等を省略した抜粋であり、ビルド・Lint実行は行っていない。

- [03-01 配送先変更をScenePresenterと要件Presenterへ組み立てる](#case-03-01)
- [03-02 バーコード読み取りSDKの生存期間を設計する](#case-03-02)

<a id="case-03-01"></a>
### 03-01. 配送先変更をScenePresenterと要件Presenterへ組み立てる

**関連する判断基準**：[§2.1](../policies/03_ARCHITECTURE_RULES.md#s-2-1)、[§3](../policies/03_ARCHITECTURE_RULES.md#s-3)、[§4](../policies/03_ARCHITECTURE_RULES.md#s-4)、[§7](../policies/03_ARCHITECTURE_RULES.md#s-7)

**状況**：注文詳細画面で配送先を変更する。住所入力後に確認ダイアログ、更新API、結果に応じた画面の再表示が必要。他の画面でも同じ住所変更フローを利用する予定が確定している。

| 処理 | 配置先 |
|---|---|
| 住所変更ボタンの通知・詳細画面の更新 | ScenePresenter |
| 確認、更新、要件内の表示制御 | ChangeAddressPresenter（要件Presenter） |
| 配送先を変更する業務上の挙動 | ChangeAddressUseCase |
| 住所値の不変条件 | Address Entity |
| 注文の取得・更新 | Repository |
| APIの送受信・外部型の変換 | Service / Wrapper（必要な責務のみ） |

```swift
@MainActor
protocol ChangeAddressInput {
    func execute(_ address: Address) async throws -> Order
}

@MainActor
struct ChangeAddressPresenter: ChangeAddressInput {
    let useCase: ChangeAddressUseCase
    let router: AddressRouter

    func execute(_ address: Address) async throws -> Order {
        guard await router.confirmChange() else {
            throw AddressChangeError.cancelled
        }
        router.showIndicator()
        defer { router.hideIndicator() }
        return try await useCase.execute(address)
    }
}
```

**実践手順**：確認キャンセルの契約を決め、ScenePresenterの同期InputからTaskを開始して結果を受け取る。キャンセルと通信エラーを区別し、成功時のみ注文詳細のViewStateを更新する。Assemblerで利用側の契約へ実装を注入する。要件Presenterには独立した画面状態を持たせない。

**確認**：確認キャンセル時は更新なし、更新失敗時は従来の住所が維持され、インジケータは成功・失敗・キャンセルで解除される。住所変更の業務上の原子性は外部契約・Domain側で別途保証する。共有が不要で小さな要件ならprivate funcでも十分。

**演習**：住所変更が二画面にまたがる場合、画面横断の制御と業務処理の違いを説明する。

<a id="case-03-02"></a>
### 03-02. バーコード読み取りSDKの生存期間を設計する

**関連する判断基準**：[§6](../policies/03_ARCHITECTURE_RULES.md#s-6)、[§7](../policies/03_ARCHITECTURE_RULES.md#s-7)、[§9.7](../policies/03_ARCHITECTURE_RULES.md#s-9-7)

**状況**：商品のバーコードを連続読み取りする画面で、OSやSDKからdelegateイベントが届く。画面離脱後もカメラが動き続ける不具合が出た。

**進め方**

1. 読み取りの開始・停止・失敗・権限拒否を契約として整理する。SDKの具体型はWrapperに閉じる。
2. SDKインスタンスの所有者を特定し、必要ならSceneまたはFlowのAssemblerで一つ生成する。画面が終了したら停止し、delegate登録を解除する。
3. Serviceは必要な能力を提供し、Presenterは利用開始と停止、受信結果に応じた画面制御を行う。SDKがUIを要求する場合は技術仕様を確認して境界を決める。
4. 実際のdelegate配送スレッドを確認し、UI反映はMainActorに渡す。画面破棄と遅延イベントの競合も扱う。

| 条件 | 期待結果 |
|---|---|
| 許可済み・画面表示 | 読み取り開始 |
| 権限拒否 | 合意した案内を表示、開始しない |
| 画面離脱 | 停止・登録解除 |
| 停止後の遅延イベント | 破棄済み画面を更新しない |

**検証**：Wrapperのテストダブルでイベントを制御し、実機でカメラ・権限・登録解除を別途確認する。すべての依存をSingletonにするのではなく、共有の必要性と解放条件から判断する。

**演習**：画面をまたいで読み取りを続ける要件が追加された場合、Scopeをどう変更するか。

**学習段階別の利用**：Level 1 は手順に沿って実践、Level 2 は各手順の目的を説明、Level 3 は演習の条件変更に対して判断、Level 4 は他の案との比較とレビュー、Level 5 は繰り返す問題を仕組みに還元する。実際の作業の要求・リスクに応じて選ぶ。
