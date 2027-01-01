# Testing Policy — 実践ガイド

原本：[判断基準](../policies/07_TESTING_POLICY.md)。この文書は実践時の参照順・記入例を示す。独立した規則・例外の承認基準ではない。

## 作業別の参照ルート

| 作業 | 実践方法（例） | 判断基準 |
|---|---|---|
| テスト対象を選ぶ | 要件の条件・結果を整理し、価値の四観点と境界表で検証範囲を選ぶ。 | [§2](../policies/07_TESTING_POLICY.md#s-2) |
| PresenterTestを作る | 外部入力を設定し、公開Inputから観測可能な結果まで確認する。 | [§3](../policies/07_TESTING_POLICY.md#s-3) |
| 非同期・環境依存を検証する | 完了ハンドル、独立状態、実環境確認の範囲を確認する。 | [§4](../policies/07_TESTING_POLICY.md#s-4) |
| 検証結果を報告する | 成功・失敗・未確認を整理し、CIの実行範囲を確認する。 | [§7](../policies/07_TESTING_POLICY.md#s-7) |

## 実践・学習資料

- [比較例・関連原則](../knowledge/07_EXAMPLES.md)
- [理論的根拠・出典対応表](../knowledge/07_REFERENCES.md)
- [学習段階別参照マップ](../education/LEARNING_PATH.md)

<a id="g-async"></a>
## 非同期テストの完了待ちの例

```swift
let task = presenter.tappedLogin()
await task.value
// Output、Router、必要な外部副作用を検証する。
```

## ケーススタディ — ポリシーを実際の作業に適用する

以下は教材用に設定した仮想事例であり、実案件の確定仕様や追加の規則ではない。既存の判断基準を適用する過程を示す。Swiftコードは依存型等を省略した抜粋であり、ビルド・Lint実行は行っていない。

- [07-01 クーポン適用のPresenterTestを古典学派で作る](#case-07-01)
- [07-02 非同期の応答順を制御して回帰を検出する](#case-07-02)
- [07-03 キャッシュ付き商品取得のテストを重複させない](#case-07-03)
- [07-04 外部サービスの異常応答を擬似サーバで再現する](#case-07-04)

<a id="case-07-01"></a>
### 07-01. クーポン適用のPresenterTestを古典学派で作る

**関連する判断基準**：[§1.1](../policies/07_TESTING_POLICY.md#s-1-1)、[§2](../policies/07_TESTING_POLICY.md#s-2)、[§3](../policies/07_TESTING_POLICY.md#s-3)、[§5](../policies/07_TESTING_POLICY.md#s-5)

**状況**：クーポン入力画面。適用成功で割引後金額を表示し、期限切れではエラーを表示して現在の金額を保持する。

| 境界 | テスト時の構成 |
|---|---|
| Presenter / ApplyCouponUseCase / Service | 実装 |
| Coupon API Wrapper | Stubで外部応答を制御 |
| カートRepository | 独立したInMemory実装またはFake |
| Router | Spyで必要なダイアログ操作を観測 |

**手順**：テスト専用Assemblerで毎回新しいカート状態とWrapperを構成する。まず業務上の境界値（期限・対象商品・上限）のUseCaseテストを設計し、Presenterでは画面操作に必要な組み合わせを確認する。Outside-inで画面の受入テストを先に書いてもよい。

```swift
@MainActor
func testExpiredCouponKeepsCurrentTotal() async {
    let fixture = CouponTestAssembly.make(total: 3_000)
    fixture.wrapper.response = .expired

    let task = fixture.presenter.didTapApplyButton(code: "EXPIRED")
    await task.value

    XCTAssertEqual(fixture.repository.cart.total, 3_000)
    XCTAssertEqual(fixture.router.lastError, .expired)
}
```

| パターン | 期待結果 |
|---|---|
| 有効 | 割引後金額、状態保存 |
| 期限切れ | 元の金額を維持、エラー表示 |
| 通信失敗 | 元の金額を維持、合意済みの案内 |
| 連打 | 要件に従って二重適用を防ぐ |

**検証の価値**：UseCaseをMockにしないので、組み合わせによる回帰を検出できる。内部func呼び出し順ではなく、状態・表示・必要な外部副作用を見る。実サーバの有効期限・時刻・通信契約は別途検証する。

**演習**：割引ロジックをEntityに移してもテストが維持されることを確かめる。

<a id="case-07-02"></a>
### 07-02. 非同期の応答順を制御して回帰を検出する

**関連する判断基準**：[§3](../policies/07_TESTING_POLICY.md#s-3)、[§4](../policies/07_TESTING_POLICY.md#s-4)、[§5](../policies/07_TESTING_POLICY.md#s-5)

**状況**：検索画面のテストが `sleep(1)` で応答を待つため、CIの負荷によって成功・失敗が変わる。応答が逆順になった際の仕様も未検証。

**手順**：外部WrapperのStubにリクエストごとの応答を保持する仕組みを用意する。テストごとに独立したインスタンスを生成し、リクエストが到達したことを確認してから、指定した順番で応答を返す。Continuationを使う場合は登録と完了を同期させ、二重resumeを防ぎ、キャンセル・終了時に全待機を解放する。

```text
Arrange: 検索AとBの応答をテスト側から解放できるようにする
Act: A開始 → A到達を待つ → B開始 → B到達を待つ
     B応答 → Bの完了を待つ → A応答 → Aの完了を待つ
Assert: 表示されている検索結果がBのままであること
```

**検証**：固定時間待ちは使わない。到達イベントと完了ハンドルの両方が必要か確認し、タイムアウトはテストが無限に待機しないための上限として使う。キャンセルを受け付けるStubの場合と受け付けないStubの場合を区別する。

**演習**：検索Aの失敗がBの成功表示を上書きしないケースを追加する。

<a id="case-07-03"></a>
### 07-03. キャッシュ付き商品取得のテストを重複させない

**関連する判断基準**：[§1.1](../policies/07_TESTING_POLICY.md#s-1-1)、[§3](../policies/07_TESTING_POLICY.md#s-3)、[§5](../policies/07_TESTING_POLICY.md#s-5)、[§6.1](../policies/07_TESTING_POLICY.md#s-6-1)

**状況**：商品詳細を取得するRepositoryがメモリキャッシュを持つ。UseCaseのテスト、Presenterのテスト、Repositoryのテストで同じキャッシュの内部呼び出し回数を検証している。

| 検証対象 | 実践する確認 |
|---|---|
| Repository | キャッシュ有無・失効・更新失敗・独立状態 |
| UseCase | 業務上の取得条件や結果の契約 |
| Presenter | 画面表示、失敗時の扱い、必要な再取得の選択 |
| 統合環境 | 実際のAPI・キャッシュ保存方式・データ整合性 |

**手順**：キャッシュの失効条件を先に決め、必要なら制御できる時刻の境界を利用する。内部の実装を置き換えても取得契約が変わらないなら、上位のテストが壊れない構成にする。ただし「手動更新は必ず新しい情報を取得する」など要求であれば上位でも検証する。

**確認**：四本の柱で重複テストの追加価値を評価する。カバレッジが減っても要求の検証が維持されるなら合理的な場合がある。テストを削除する場合はどの検証が残るかを説明する。

**演習**：通信失敗時に古いキャッシュを表示する要求が追加された場合、どの層で何を検証するか。

<a id="case-07-04"></a>
### 07-04. 外部サービスの異常応答を擬似サーバで再現する

**関連する判断基準**：[§2](../policies/07_TESTING_POLICY.md#s-2)、[§6.1](../policies/07_TESTING_POLICY.md#s-6-1)、[§7](../policies/07_TESTING_POLICY.md#s-7)

**状況**：配送追跡APIの障害が実環境でしか再現できず、確認作業が外部チームの都合に依存している。

| 検証環境 | 目的 | 検証しないこと |
|---|---|---|
| Wrapper Stub | Presenter・UseCaseの動作パターン | 実通信の成立 |
| 擬似HTTPサーバ | リクエスト・デコード・エラー変換 | 実サーバとの互換性全体 |
| 実接続環境 | 認可、実際の形式・契約 | 再現困難な全障害パターン |

**手順**：合意されたAPI契約から正常応答・認可失敗・サーバエラー・不正JSON・遅延のシナリオを用意する。検証ジョブごとに応答設定を分離し、並列実行時の混入を防ぐ。擬似設定を本番へ持ち込まないようビルド構成と配布前確認を設ける。機密データは利用しない。

**確認**：ステータスと業務エラーを別々に検証する。擬似環境での成功と実接続の成功を報告上分ける。

**演習**：外部仕様が変わったとき、擬似サーバの契約を同期する運用を提案する。

**学習段階別の利用**：Level 1 は手順に沿って実践、Level 2 は各手順の目的を説明、Level 3 は演習の条件変更に対して判断、Level 4 は他の案との比較とレビュー、Level 5 は繰り返す問題を仕組みに還元する。実際の作業の要求・リスクに応じて選ぶ。
