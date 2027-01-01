# Coding Policy — 実践ガイド

原本：[判断基準](../policies/06_CODING_POLICY.md)。この文書は実践時の参照順・記入例を示す。独立した規則・例外の承認基準ではない。

## 作業別の参照ルート

| 作業 | 実践方法（例） | 判断基準 |
|---|---|---|
| 実装前・実装中 | 処理の概要・名前・条件・状態を対象箇所に合わせて確認する。 | [§1](../policies/06_CODING_POLICY.md#s-1) |
| 条件分岐を改善する | 条件が前提か実行条件かを確認し、中断の影響範囲を見直す。 | [§4.2](../policies/06_CODING_POLICY.md#s-4-2) |
| SwiftLintへの対応 | 原因を特定し、下記の早見表と実践教材から改善案を選ぶ。 | [§11.2](../policies/06_CODING_POLICY.md#s-11-2) |

## 実践・学習資料

- [比較例・関連原則](../knowledge/06_EXAMPLES.md)
- [理論的根拠・出典対応表](../knowledge/06_REFERENCES.md)
- [学習段階別参照マップ](../education/LEARNING_PATH.md)
- [SwiftLint の警告から学ぶコーディングテクニック](../knowledge/swiftlint-design-guide.md)

<a id="g-lint"></a>
## Lint警告の読み取り早見表

#### アンチパターンとベストプラクティス

| 警告・着眼点 | 表面的な対応 | 検討すべき改善 |
|---|---|---|
| `function_body_length` | 行数だけを基準に分割 | 処理概要と詳細を分離し、意味のある名前を付ける |
| `file_length` / `type_body_length` | extension へ移すだけ | 型の責務と変更理由を確認する |
| `function_parameter_count` | 全引数を一つの型に詰める | 情報の意味と処理の責務を整理する |
| `cyclomatic_complexity` | 条件を guard や別関数に移すだけ | 判断の責務・分岐の目的・中断範囲を確認する |
| `force_unwrapping` | guard で無条件に終了する | Optional の必要性と生成時の不変条件を確認する |
| `force_cast` | as? で失敗を黙殺する | 型情報を維持し、外部境界で変換する |
| `no_magic_numbers` | 定数を一箇所に集めるだけ | 数値の意味と業務知識の所在を確認する |
| `unhandled_throwing_task` | try? でエラーを捨てる | エラー処理の責務と終了時の処理を定義する |

## ケーススタディ — ポリシーを実際の作業に適用する

以下は教材用に設定した仮想事例であり、実案件の確定仕様や追加の規則ではない。既存の判断基準を適用する過程を示す。Swiftコードは依存型等を省略した抜粋であり、ビルド・Lint実行は行っていない。

- [06-01 検索結果の更新で古い応答が新しい画面を上書きする](#case-06-01)
- [06-02 予約結果の正常値と業務エラーを一つのOptionalにしない](#case-06-02)
- [06-03 取得と更新が同じメソッドに隠れている](#case-06-03)

<a id="case-06-01"></a>
### 06-01. 検索結果の更新で古い応答が新しい画面を上書きする

**関連する判断基準**：[§6.2](../policies/06_CODING_POLICY.md#s-6-2)、[§8.1](../policies/06_CODING_POLICY.md#s-8-1)、[§9.2](../policies/06_CODING_POLICY.md#s-9-2)

**状況**：検索条件を素早く変更すると、先に開始した検索が遅れて完了し、新しい条件の表示を上書きする。

```swift
@MainActor
func didChangeQuery(_ query: String) -> Task<Void, Never> {
    searchTask?.cancel()
    let id = UUID()
    currentRequestID = id
    update(.loading(query))

    let task = Task {
        do {
            let products = try await searchUseCase.execute(query)
            try Task.checkCancellation()
            guard currentRequestID == id else { return }
            update(.loaded(products))
        } catch is CancellationError {
            // 次の検索、または画面離脱の処理が状態を管理する。
        } catch {
            guard currentRequestID == id, !Task.isCancelled else { return }
            update(.failed(error))
        }
    }
    searchTask = task
    return task
}
```

**判断**：最新の検索だけを表示する要件がある場合の例。キャンセルだけでは外部SDKが処理を止める保証がないため、結果を反映する直前にも識別子を確認する。旧リクエストの終了処理が新リクエストのインジケータを消さないよう、状態の所有者も明確にする。

**手順**：検索Aを開始→Bを開始→Bの応答を返す→Aの応答を返す順序でテストする。時間待ちではなく外部応答を制御する。画面離脱時は所有するTaskをキャンセルし、参照の保持・解除を検討する。単独キャンセル時の表示状態は別途要件を決める。

**確認**：Aの成功・失敗がBの状態に影響しない。空文字やデバウンスの要件は未定なら勝手に追加しない。

**演習**：検索A/Bの応答順を逆にしても最新条件だけが表示されることを検証する。

<a id="case-06-02"></a>
### 06-02. 予約結果の正常値と業務エラーを一つのOptionalにしない

**関連する判断基準**：[§6.1](../policies/06_CODING_POLICY.md#s-6-1)、[§9.2](../policies/06_CODING_POLICY.md#s-9-2)、[§11.2](../policies/06_CODING_POLICY.md#s-11-2)

**状況**：予約APIを呼び出す関数が `Reservation?` を返し、満席・通信失敗・レスポンス不正のすべてが `nil` になる。Presenterはエラーの内容を判別できない。

```swift
// 改善前：nil の意味が複数ある
func reserve(_ request: Request) async -> Reservation?

// 改善案：成功値と失敗を契約で区別する
func reserve(_ request: Request) async throws -> Reservation

enum ReservationError: Error {
    case unavailable
    case invalidResponse
    case connectionFailed
}
```

**進め方**：予約の成功と失敗の契約を確定し、Wrapperで外部エラーを隔離する。予約済みだが応答を受信できなかったケースは単純な通信失敗と区別し、再試行による二重予約を防ぐためにサーバ側契約を確認する。Presenterはエラーに応じた表示や後続処理を決める。

| ケース | 期待する動作 |
|---|---|
| 成功 | 予約内容を表示 |
| 満席 | 代替候補または案内（要件次第） |
| 応答不正 | 成功として扱わない |
| 結果不明 | 再取得・再試行の契約を確認 |

**検証**：正常・業務エラー・外部エラーの結果を確認する。APIが結果不明を表現し得るなら、上の簡略エラー型だけで十分かを再検討する。

**演習**：予約が存在しないことを正常な結果として扱う検索APIでは、Optionalにどんな意味があるか。

<a id="case-06-03"></a>
### 06-03. 取得と更新が同じメソッドに隠れている

**関連する判断基準**：[§2.1](../policies/06_CODING_POLICY.md#s-2-1)、[§5.2](../policies/06_CODING_POLICY.md#s-5-2)、[§9.1](../policies/06_CODING_POLICY.md#s-9-1)

**状況**：`getCart()` がサーバから情報を取得するだけでなく、期限切れの商品を削除する。商品数を表示する画面でも呼び出され、利用者が操作していないのにカートの内容が変わる。

```swift
let cart = try await getCartUseCase.execute()
// 取得するだけならこの呼び出しで終了する。

try await removeExpiredCartItemsUseCase.execute()
let refreshed = try await getCartUseCase.execute()
```

**判断**：業務上必ず期限切れを除外したカートを返す要求であれば、一連の挙動が取得契約の一部である可能性がある。表示から除外するだけなのか、永続データを削除するのか、別の操作として成立するのかを確認する。

**進め方**：全呼び出し元の期待する副作用を確認する。独立した削除であれば意味を表すUseCaseに分け、実行の責務を適切なフローへ移す。必須の業務上の整合性ならDomain側で保証する。名前だけの変更で問題を終わらせない。

**確認**：取得のみで永続状態が変わらない、削除の失敗が黙殺されない、複数端末・並行操作時の契約が成立する。

**演習**：キャッシュ更新は取得の内部実装として許容される場合がある。業務データの変更との違いを説明する。

**学習段階別の利用**：Level 1 は手順に沿って実践、Level 2 は各手順の目的を説明、Level 3 は演習の条件変更に対して判断、Level 4 は他の案との比較とレビュー、Level 5 は繰り返す問題を仕組みに還元する。実際の作業の要求・リスクに応じて選ぶ。
