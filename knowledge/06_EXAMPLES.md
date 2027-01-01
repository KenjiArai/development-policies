# CODING POLICY — 比較例・関連原則

元の項番と行位置を保持した教材。例示は新しい必須規則ではない。判断基準は [原本](../policies/06_CODING_POLICY.md)、実践方法は [実践ガイド](../guidelines/06_CODING_POLICY.md) を参照。

## 1. 基本方針・可読性

<!-- 元文書 L17–18 -->
**アンチパターン:** 関数の行数だけを基準に分割し、処理を理解するために複数の関数を往復する必要が生じる。


<!-- 元文書 L19–20 -->
**ベストプラクティス:** 処理の意味と抽象度を確認し、独立した責務や下位処理を抽出する。


<!-- 元文書 L21–22 -->
**比較例の解説:** 技法の適用回数ではなく、読み手が理解するために必要な情報と変更時の影響範囲を減らせる。


## 1. 基本方針・可読性 / 1.1 文章を書くようにコードを書く

<!-- 元文書 L37–38 -->
**アンチパターン:** ログインの流れの途中に SDK の設定、レスポンスの解析、保存形式への変換を直接書き、全体の目的と細かな実現方法を混在させる。


<!-- 元文書 L39–40 -->
**ベストプラクティス:** 「認証する → 認証情報を保存する → 次の画面を表示する」という流れを、その役割の言葉で記述する。各手順の詳細は担当する処理へ委ね、必要なときに読み進められるようにする。


<!-- 元文書 L41–42 -->
**比較例の解説:** 概要が実行可能な処理の骨格として残り、読み手は全体を理解してから詳細を確認できる。実際の順序、分岐、失敗時の中断は要求に従う。


## 2. 命名と公開契約 / 2.1 名前と挙動を合わせる

<!-- 元文書 L64–73 -->
**アンチパターン — 単位が異なる値を曖昧な名前で扱う**

```swift
let timeout = 5000
let elapsed = 6.0
if elapsed > Double(timeout) {
    cancelRequest()
}
```


<!-- 元文書 L74–84 -->
**ベストプラクティス — 単位を名前に含め、比較時に揃える**

```swift
let timeoutMilliseconds = 5000.0
let elapsedSeconds = 6.0
let timeoutSeconds = timeoutMilliseconds / 1000
if elapsedSeconds > timeoutSeconds {
    cancelRequest()
}
```


<!-- 元文書 L85–86 -->
**比較例の解説:** 前提はタイムアウトが5秒、経過時間が6秒であること。単位の不一致による誤判定を防ぎ、呼び出し側で数値の意味を推測する必要がなくなる。Duration 等の単位付き型が適切なら、それを優先してよい。


## 2. 命名と公開契約 / 2.2 操作の意味を統一する

<!-- 元文書 L110–117 -->
**アンチパターン — View が後続の処理を指示する**

```swift
Button("ログイン") {
    presenter.authenticateAndShowHome()
}
```


<!-- 元文書 L118–125 -->
**ベストプラクティス — 発生した事象を Presenter に伝える**

```swift
Button("ログイン") {
    presenter.tappedLogin()
}
```


<!-- 元文書 L126–127 -->
**比較例の解説:** View は操作を通知するだけでよく、認証成功後にホームを表示するか、追加認証へ進むかといった判断を Presenter 側に閉じられる。要求変更時に View の契約を変える必要が減る。


## 3. コードの表現と整形 / 3.1 短さより理解しやすさ

<!-- 元文書 L143–148 -->
**アンチパターン — 一つの式に複数の意味が含まれている**

```swift
let message = "\(items.filter { $0.isSelected }.count)/\(items.count) 件選択中"
```


<!-- 元文書 L149–156 -->
**ベストプラクティス — 表示する情報の意味を明確にする**

```swift
let selectedCount = items.filter { $0.isSelected }.count
let totalCount = items.count
let message = "\(selectedCount)/\(totalCount) 件選択中"
```


<!-- 元文書 L157–158 -->
**比較例の解説:** 中間変数によって、件数の算出と表示文字列の組み立てを区別できる。コードは長くなるが、式を読み解く負担が減り、表示する情報の変更箇所も明確になる。


## 3. コードの表現と整形 / 3.2 一項目一行と末尾カンマを組み合わせる

<!-- 元文書 L167–175 -->
**アンチパターン** — 追加時に既存項目の行も変更される。

```swift
let items = [
    "Apple",
    "Orange"
]
```


<!-- 元文書 L176–184 -->
**ベストプラクティス** — 配列の各項目を独立した行とし、末尾にもカンマを置く。

```swift
let items = [
    "Apple",
    "Orange",
]
```


<!-- 元文書 L185–186 -->
**比較例の解説:** 末尾への追加・削除に伴う既存行の変更を減らす。`trailing_comma` と複数行の記述方法を組み合わせることで、差分の明瞭性を高める。関数引数・条件式等へ応用する際は構文の制約に従う。


## 4. 条件式と判断 / 4.1 条件は素直に読む

<!-- 元文書 L200–208 -->
**アンチパターン — 否定を重ねて判断する**

```swift
let isSubmitDisabled = email.isEmpty || password.isEmpty
if !isSubmitDisabled {
    submit()
}
```


<!-- 元文書 L209–217 -->
**ベストプラクティス — 実行したい条件を肯定形で表す**

```swift
let canSubmit = !email.isEmpty && !password.isEmpty
if canSubmit {
    submit()
}
```


<!-- 元文書 L218–219 -->
**比較例の解説:** 入力欄に値がある場合に送信する前提で、呼び出し箇所で否定条件を反転して解釈する必要がなくなる。条件の意味と実行する処理が対応する。


## 4. 条件式と判断 / 4.2 前提条件と実行条件を区別し、中断範囲を局所化する

<!-- 元文書 L233–244 -->
**アンチパターン** — 通知しない場合、完了の記録まで中断される。

```swift
func update() {
    updateProfile()
    guard isNotificationEnabled else { return }
    guard hasPermission else { return }
    notify()
    recordCompletion()
}
```


<!-- 元文書 L245–259 -->
**ベストプラクティスの一例** — 通知の条件をその振る舞いに閉じ込める。

```swift
func update() {
    updateProfile()
    notifyIfNeeded()
    recordCompletion()
}

private func notifyIfNeeded() {
    guard isNotificationEnabled, hasPermission else { return }
    notify()
}
```


<!-- 元文書 L260–263 -->
**比較例の解説:** 完了記録が通知の有無にかかわらず必要という要求を想定する。通知条件が全体の処理概要として重要なら `if isNotificationEnabled, hasPermission { notify() }` と呼び出し元に記述してよい。`guard` に置き換えるだけでは複雑度が下がるとは限らない。詳細は 5.1、5.2 および 11.2 を参照する。

> 処理を隠蔽しても、意図は隠蔽しない。


## 5. 関数と処理フロー / 5.1 関数を小さく保つ — 一つの関数に一つの意味

<!-- 元文書 L277–290 -->
**アンチパターン — 画面更新と文字列整形の詳細が混在する**

```swift
func updateProfile(_ profile: Profile) {
    let first = profile.firstName.trimmingCharacters(in: .whitespaces)
    let last = profile.lastName.trimmingCharacters(in: .whitespaces)
    viewState.displayName = [first, last]
        .filter { !$0.isEmpty }
        .joined(separator: " ")
    viewState.email = profile.email
    output.update(viewState)
}
```


<!-- 元文書 L291–307 -->
**ベストプラクティス — 独立した表示名の組み立てを抽出する**

```swift
func updateProfile(_ profile: Profile) {
    viewState.displayName = makeDisplayName(profile)
    viewState.email = profile.email
    output.update(viewState)
}

private func makeDisplayName(_ profile: Profile) -> String {
    [profile.firstName, profile.lastName]
        .map { $0.trimmingCharacters(in: .whitespaces) }
        .filter { !$0.isEmpty }
        .joined(separator: " ")
}
```


<!-- 元文書 L308–309 -->
**比較例の解説:** 画面更新の流れと文字列整形の詳細を別々に理解できる。表示名の生成規則が画面固有である前提のため private 関数で十分であり、独立した要求になれば配置を見直す。


## 5. 関数と処理フロー / 5.2 上から読めば処理が分かる

<!-- 元文書 L323–332 -->
**アンチパターン — 一部の処理を省略する条件で関数全体を終了する**

```swift
func saveAndClose() async throws {
    guard viewState.hasChanges else { return }
    try await saveProfileUseCase.execute(viewState.profile)
    router.close()
}
```


<!-- 元文書 L333–343 -->
**ベストプラクティス — 保存の省略と画面の終了を区別する**

```swift
func saveAndClose() async throws {
    if viewState.hasChanges {
        try await saveProfileUseCase.execute(viewState.profile)
    }
    router.close()
}
```


<!-- 元文書 L344–345 -->
**比較例の解説:** 変更があれば保存し、変更がなくても画面を閉じる。保存失敗時は閉じないという要求を前提とする。改善前は変更がない場合に画面が閉じない。改善後は各操作の実行条件が明確になる。ここでは Input から呼ばれる非同期補助処理を例示している。


## 6. 変数と状態管理 / 6.1 覚えておくことを減らす

<!-- 元文書 L362–371 -->
**アンチパターン — 排他的な状態を複数の Bool で管理する**

```swift
struct ViewState {
    var isLoading = false
    var isSuccess = false
    var isError = false
}
```


<!-- 元文書 L372–386 -->
**ベストプラクティス — 排他的な状態を一つの型で表現する**

```swift
enum LoadingState {
    case idle
    case loading
    case success
    case failure
}

struct ViewState {
    var loadingState: LoadingState = .idle
}
```


<!-- 元文書 L387–388 -->
**比較例の解説:** 同時に成立しない状態を型で表すことで、成功と失敗が同時に true になるなどの矛盾を防げる。更新時に複数のフラグを揃える必要もなくなる。


## 6. 変数と状態管理 / 6.2 状態と通知を区別する

<!-- 元文書 L401–407 -->
**アンチパターン — 関連する表示情報を個別に通知する**

```swift
nameOutput.send(profile.name)
emailOutput.send(profile.email)
```


<!-- 元文書 L408–415 -->
**ベストプラクティス — 関連する表示情報をまとめて通知する**

```swift
viewState.name = profile.name
viewState.email = profile.email
output.update(viewState)
```


<!-- 元文書 L416–417 -->
**比較例の解説:** 名前とメールアドレスを一体として更新する要求なら、新しい名前と古いメールアドレスが混在する中間状態を View に通知せずに済む。ViewState は値型であり、一度の通知で反映する前提とする。


## 7. 型・抽象化・共通化 / 7.1 抽象化には理由を持つ

<!-- 元文書 L433–446 -->
**アンチパターン — 差し替えや公開範囲限定の必要がない型を抽象化する**

```swift
protocol PriceFormatterProtocol {
    func format(_ amount: Decimal) -> String
}

struct PriceFormatter: PriceFormatterProtocol {
    func format(_ amount: Decimal) -> String {
        amount.formatted()
    }
}
```


<!-- 元文書 L447–452 -->
**ベストプラクティス — 標準機能で目的を満たす**

```swift
let priceText = amount.formatted()
```


<!-- 元文書 L453–454 -->
**比較例の解説:** 単に数値をロケールに応じた文字列にする要求なら、独自型と契約を経由する必要がなくなる。通貨や独自の表示規則が必要なら、その規則を表す型や標準の書式指定を検討する。


## 7. 型・抽象化・共通化 / 7.2 似ていることと同じことは違う

<!-- 元文書 L467–478 -->
**アンチパターン — 異なる要求を類似した処理としてまとめる**

```swift
func canPerformAction(
    isAdult: Bool,
    hasVerifiedEmail: Bool,
    isPurchase: Bool
) -> Bool {
    isAdult && (isPurchase || hasVerifiedEmail)
}
```


<!-- 元文書 L479–490 -->
**ベストプラクティス — 異なる要求を独立した判断として表現する**

```swift
func canPurchase(isAdult: Bool) -> Bool {
    isAdult
}

func canRegister(isAdult: Bool, hasVerifiedEmail: Bool) -> Bool {
    isAdult && hasVerifiedEmail
}
```


<!-- 元文書 L491–492 -->
**比較例の解説:** 購入と登録が独立して変更される要求である前提では、一方の変更が他方の条件に影響するリスクを減らせる。実際に独立した業務判断なら UseCase 等に配置する。共通する機械的な下位処理は再利用してよい。


## 8. 非同期処理 / 8.1 非同期処理の開始・完了・所有を明確にする

<!-- 元文書 L510–520 -->
**アンチパターン — 非同期処理の完了を待たずに次の処理へ進む**

```swift
@MainActor
func tappedRefresh() {
    router.showIndicator()
    Task { await refresh() }
    router.hideIndicator()
}
```


<!-- 元文書 L521–534 -->
**ベストプラクティス — 完了と後処理を同じ Task にまとめる**

```swift
@MainActor
@discardableResult
func tappedRefresh() -> Task<Void, Never> {
    router.showIndicator()
    return Task {
        defer { router.hideIndicator() }
        await refresh()
    }
}
```


<!-- 元文書 L535–536 -->
**比較例の解説:** refresh が非 throwing で、単一実行を前提とする例。処理完了までインジケータを維持し、呼び出し元やテストから Task の完了を待てる。画面終了時のキャンセルや連打の制御が必要なら Task の所有者が保持・管理する。


## 9. エラーと副作用 / 9.1 取得と変更を区別する — 副作用を隠さない

<!-- 元文書 L551–560 -->
**アンチパターン — 参照操作に独立した変更を隠す**

```swift
func getUnreadMessages() -> [Message] {
    let messages = repository.getUnreadMessages()
    repository.markAsRead(messages.map(\.id))
    return messages
}
```


<!-- 元文書 L561–567 -->
**ベストプラクティス — 取得と既読化を明示する**

```swift
let messages = repository.getUnreadMessages()
repository.markAsRead(messages.map(\.id))
```


<!-- 元文書 L568–569 -->
**比較例の解説:** 未読一覧の参照と既読化が独立した操作である前提では、参照だけの利用元で意図せず既読化することを防げる。両操作を原子的に行う要求なら、意味を示す名前の単一操作として定義する。


## 9. エラーと副作用 / 9.2 エラーも契約の一部である

<!-- 元文書 L582–591 -->
**アンチパターン — 失敗時に必要な後処理が実行されない**

```swift
func reload() async throws {
    router.showIndicator()
    try await reloadUseCase.execute()
    router.hideIndicator()
}
```


<!-- 元文書 L592–601 -->
**ベストプラクティス — 終了時に必ず必要な後処理を行う**

```swift
func reload() async throws {
    router.showIndicator()
    defer { router.hideIndicator() }
    try await reloadUseCase.execute()
}
```


<!-- 元文書 L602–603 -->
**比較例の解説:** 正常終了とエラーによる終了の両方でインジケータを閉じられる。エラー自体は呼び出し元へ伝播する。並行実行やキャンセル時の表示管理は別途要求に応じて設計する。


## 10. コメントとログ / 10.1 コードで伝わらないことを補う

<!-- 元文書 L618–624 -->
**アンチパターン — コードを言い換えるだけのコメント**

```swift
// ユーザー情報を取得する。
let user = try await requestUserUseCase.execute()
```


<!-- 元文書 L625–632 -->
**ベストプラクティス — 取得方法を選んだ背景を説明する**

```swift
// 契約変更直後の古い情報を使用しないため、
// キャッシュを経由せず最新情報を取得する。
let user = try await requestUserUseCase.execute()
```


<!-- 元文書 L633–634 -->
**比較例の解説:** 処理の内容はコードから読み取れる。コメントでキャッシュを使わない理由を残すと、将来 fetch に変更しようとする読み手が要求上の制約を理解できる。


## 10. コメントとログ / 10.2 ログには実行時の事実を残す

<!-- 元文書 L646–651 -->
**アンチパターン — 調査に必要な情報がなく、機密情報を出力する**

```swift
logger.error("Login failed: \(credentials)")
```


<!-- 元文書 L652–657 -->
**ベストプラクティス — 安全な診断情報を記録する**

```swift
logger.error("Login failed: code=\(failureCode), trace=\(traceID)")
```


<!-- 元文書 L658–659 -->
**比較例の解説:** 原因の分類と処理の追跡に役立つ情報を残しつつ、認証情報の流出を防ぐ。failureCode と traceID は機密情報や個人情報を含まない診断用の値とする。


## 11. ルールの適用

<!-- 元文書 L673–674 -->
**アンチパターン:** すべての関数に一律の行数制限を課し、超過しただけで修正を必須とする。


<!-- 元文書 L675–676 -->
**ベストプラクティス:** 書式など機械的に判定できる規則は Lint で扱い、関数の分割は責務・抽象度・読みやすさをレビューで確認する。


<!-- 元文書 L677–678 -->
**比較例の解説:** 自動化の効果を得ながら、意味に依存する判断を単純な数値で代替することによる不要な修正を防げる。


## 11. ルールの適用 / 11.1 実装方針を共有し、理解を段階的に深める

<!-- 元文書 L691–692 -->
**アンチパターン:** 初学者に原則名だけを伝えて実装を任せ、同じ記法や構造を毎回指摘する。


<!-- 元文書 L693–694 -->
**ベストプラクティス:** 実装例と検証手段を共有し、レビューで理由を学び、反復する問題を共通資産に反映する。


<!-- 元文書 L695–696 -->
**比較例の解説:** 一定の実装品質を維持しながら、より高度な判断へ学習を広げられる。


## 11. ルールの適用 / 11.2 静的解析の警告から設計上の問題を読み取る / アンチパターンとベストプラクティス

<!-- 元文書 L735–736 -->
**比較例の解説** — 警告が消えても、責務の混在、仕様の欠落、依存関係の問題が残る場合がある。上記は判断の着眼点であり、各ルールが設計上の問題を直接検出することを意味しない。詳細なコード例は [SwiftLint 実践ガイド](swiftlint-design-guide.md) を参照する。
