# SwiftLintの警告から学ぶコーディングテクニック

## 警告から設計上の問題を読み取り、構造を改善する

開発メンバー向け実践ガイド | 2026-12-11

本教材は [Coding Policy](../policies/06_CODING_POLICY.md) の実践例であり、警告への対応・例外管理の判断基準は同ポリシー 11.2 を原本とする。レビューは [Review Policy](../policies/08_REVIEW_POLICY.md) 6.1、AI の実装・自己レビューは [AI Implementation Policy](../policies/12_AI_IMPLEMENTATION_POLICY.md) 5.4 を参照する。

## 1. この教材の目的

SwiftLintは、コーディング規約に反した記述や、複雑になりつつある実装を機械的に検出するためのツールである。ただし、警告がなくなることと、コードの品質が向上することは必ずしも一致しない。

本教材では、警告をきっかけに、その背後にある問題を考え、複数のコーディングテクニックを組み合わせて改善する方法を学ぶ。

目指すのは、**安全・明瞭・簡素な実装**である。

- 安全：不正な状態や意図しない振る舞いが発生しにくい。
- 明瞭：処理の意図・責務・データの意味を読み取れる。
- 簡素：要件にない状態、依存、判定、仕組みを増やさない。

> 警告が発生した場所と、問題が存在する場所は同じとは限らない。

### 対象と前提

Swiftによるアプリ開発を対象とする。事例ではPresenter、UseCase、Repository、Wrapperなどの名称を使用するが、考え方は他のアーキテクチャや言語にも応用できる。

関連ルールは[SwiftLint公式ルール一覧](https://realm.github.io/SwiftLint/rule-directory.html)に基づく。Opt-inおよびAnalyzerルールも含むため、実際に適用されるルールや閾値はプロジェクトのSwiftLintバージョンと `.swiftlint.yml` を確認すること。事例は説明用に短縮した抜粋であり、型や依存の定義を省略している。実際のビルド・Lint実行は未検証であり、すべての例が標準閾値で警告を発生させるわけではない。「関連ルール」は着眼点であって、設計上の問題を直接検出することを意味しない。

## 2. 警告に対する基本的な考え方

| 段階 | 確認すること |
| --- | --- |
| 1. 警告を理解する | ルールは何を検出しているか。なぜ問題になり得るのか。 |
| 2. 原因を特定する | 単純な書式の問題か、処理構造や責務の問題か。 |
| 3. 改善方法を選ぶ | 意図・責務・スコープを考慮し、必要な技術を組み合わせる。 |
| 4. 妥当性を検証する | 振る舞いが維持され、複雑さや変更コストが減ったか。 |

### 改善する抽象レベルを選ぶ

| レベル | 改善対象 | 例 |
| --- | --- | --- |
| 1 | 記述 | 改行、末尾カンマ、標準APIの選択 |
| 2 | ロジック | 条件分岐、命名、関数抽出、抽象度 |
| 3 | 型・インターフェース | 状態モデル、不変条件、引数、戻り値、公開範囲 |
| 4 | アーキテクチャ | 責務分離、依存関係、所有関係、レイヤー |

上位の改善ほど優れているわけではない。問題が存在する抽象レベルで改善する。単純な記述の問題に新しいクラスやprotocolを導入する必要はない。

## 3. 実践事例

### 01. 1項目1行と末尾カンマを組み合わせる

関連ルール：[trailing_comma](https://realm.github.io/SwiftLint/trailing_comma.html)、`line_length`、`multiline_arguments`

**改善前**

```swift
let items = ["Apple", "Orange", "Banana"]
```

項目の追加や削除によって、既存の行全体が差分になる。

**表面的な改善：1項目1行だけにする**

```swift
let items = [
    "Apple",
    "Orange",
    "Banana"
]
```

末尾への追加時には既存項目にカンマを付ける必要がある。

**構造的な改善：1項目1行と末尾カンマを組み合わせる**

```swift
let items = [
    "Apple",
    "Orange",
    "Banana",
]
```

```diff
     "Banana",
+    "Grape",
 ]
```

項目の追加だけが差分に現れる。独立した項目が今後増減する場合は、1項目1行を基本とする。短く固定的な記述まで一律に展開する必要はない。末尾カンマはSwiftのバージョンと構文が許す範囲で使用する。配列・辞書の末尾カンマを必須にする設定は `mandatory_comma: true`。

**組み合わせる技術：** 1項目1行、末尾カンマ、変更の局所化。

**レビュー観点：** 1項目の変更が無関係な項目の差分を生んでいないか。

> 一つの意味を、一つの行に書く。

### 02. 前提条件と実行条件を区別し、中断範囲を局所化する

関連ルール：`cyclomatic_complexity`、`function_body_length`、`superfluous_else`

**改善前**

```swift
func update() {
    if isValid {
        updateProfile()

        if isNotificationEnabled {
            if hasPermission {
                let message = createMessage()
                let request = createRequest(message)
                sendNotification(request)
                saveNotificationHistory()
            }
        }

        recordCompletion()
    }
}
```

**表面的な改善：すべての条件をguardに置き換える**

```swift
func update() {
    guard isValid else { return }
    updateProfile()

    guard isNotificationEnabled else { return }
    guard hasPermission else { return }

    let message = createMessage()
    let request = createRequest(message)
    sendNotification(request)
    saveNotificationHistory()

    recordCompletion()
}
```

ネストは減ったが、通知条件を満たさない場合に完了記録まで実行されなくなった。元の振る舞いが変化している。また、guardへの置き換えだけで循環的複雑度が下がるとは限らない。

**根本原因：** 更新全体の前提条件と、個別処理の実行条件、処理概要と詳細が混在している。

**改善案A：条件を残し、詳細を抽出する**

```swift
func update() {
    guard isValid else { return }

    updateProfile()

    if isNotificationEnabled, hasPermission {
        notify()
    }

    recordCompletion()
}

private func notify() {
    let message = createMessage()
    let request = createRequest(message)
    sendNotification(request)
    saveNotificationHistory()
}
```

通知条件が全体フローを説明する上で重要な場合に適する。

**改善案B：条件と処理を一つの振る舞いにまとめる**

```swift
func update() {
    guard isValid else { return }

    updateProfile()
    notifyIfNeeded()
    recordCompletion()
}

private func notifyIfNeeded() {
    guard
        isNotificationEnabled,
        hasPermission
    else {
        return
    }

    let message = createMessage()
    let request = createRequest(message)
    sendNotification(request)
    saveNotificationHistory()
}
```

通知の前提条件は通知処理に閉じている。`IfNeeded` により、通知しない場合があることも呼び出し元に伝わる。実行可能性を主に表したい場合は `IfPossible` など、要件に合う名前を選ぶ。

| 入力が有効 | 通知設定が有効 | 権限あり | 更新 | 通知 | 完了記録 |
| --- | --- | --- | --- | --- | --- |
| No | 任意 | 任意 | なし | なし | なし |
| Yes | No | 任意 | あり | なし | あり |
| Yes | Yes | No | あり | なし | あり |
| Yes | Yes | Yes | あり | あり | あり |

この表を改善前後のテストケースとして利用できる。

**判断基準：** 処理全体の成立条件にはguard、条件付きで実行する処理にはifを基本とする。条件の詳細が個別処理に属するなら関数に抽出し、その内部でguardを使ってもよい。これはSwiftの言語制約ではなく、意図を明瞭にするための方針である。

**組み合わせる技術：** Guard Clause、Extract Function、SLAP（単一抽象レベルの原則）、スコープの局所化、命名、1項目1行。

**レビュー観点：** 中断されるすべての後続処理は、本当にその条件を前提としているか。

> 条件が支配する範囲と、処理を中断する範囲を一致させる。処理を隠蔽しても、意図は隠蔽しない。

### 03. 関数が長いときは抽象度を見直す

関連ルール：`function_body_length`、`closure_body_length`、`line_length`

**改善前**

```swift
func login() async throws {
    let email = viewState.email
    let password = viewState.password

    guard !email.isEmpty else { throw LoginError.emptyEmail }
    guard !password.isEmpty else { throw LoginError.emptyPassword }

    let request = LoginRequest(email: email, password: password)
    let credentials = try await service.login(request)
    try repository.save(credentials)
    router.showHome()
}
```

**表面的な改善**

```swift
func login() async throws {
    try await loginStep1()
    try await loginStep2()
    router.showHome()
}
```

分割した関数名から何をするのか分からない。関数間のデータ受け渡しのためにインスタンス変数を増やすと、不要な状態と実行順序への依存も生まれる。

**構造的な改善**

```swift
func login() async throws {
    let input = makeLoginInput()
    try validate(input)

    let credentials = try await authenticate(input)
    try saveCredentials(credentials)

    router.showHome()
}
```

認証・保存が一つのログイン業務として成立する場合は、さらにUseCaseへ移せる。

```swift
func login() async throws {
    let input = makeLoginInput()
    try await loginUseCase.execute(input)
    router.showHome()
}
```

**組み合わせる技術：** 意味単位での空行、Extract Function、SLAP、SRP、局所変数による明示的なデータ受け渡し。

**レビュー観点：** 分割された各関数の目的を一文で説明できるか。独立した責務なら適切な型・レイヤーへ移せるか。単純な処理まで過剰に抽出していないか。

> 文章を書くようにコードを書く。空行は文章の段落、関数名は文章の見出し。

### 04. 引数が多いときは情報の意味と責務を見る

関連ルール：`function_parameter_count`、`large_tuple`、`discouraged_default_parameter`

**改善前**

```swift
func register(
    firstName: String,
    lastName: String,
    email: String,
    password: String,
    postalCode: String,
    address: String,
    showIndicator: Bool,
    navigateToHome: Bool
) async throws {
    // 登録処理とUI制御
}
```

**表面的な改善**

```swift
struct RegisterParameter {
    let firstName: String
    let lastName: String
    let email: String
    let password: String
    let postalCode: String
    let address: String
    let showIndicator: Bool
    let navigateToHome: Bool
}
```

引数を一つにしても、要求する情報は8項目のままで、業務とUIの責務も混在したままである。

**構造的な改善**

```swift
struct RegistrationInput {
    let name: PersonName
    let credentials: Credentials
    let address: Address
}

struct PersonName {
    let firstName: String
    let lastName: String
}

struct Credentials {
    let email: String
    let password: String
}

struct Address {
    let postalCode: String
    let detail: String
}
```

```swift
// Presenter
func register(_ input: RegistrationInput) async throws {
    router.showIndicator()
    defer { router.hideIndicator() }

    try await registerUseCase.execute(input)
    router.showHome()
}
```

UI制御はPresenterに、登録に必要な情報はUseCaseの入力に分ける。呼び出し元ごとにUI制御が異なる要件なら、それぞれのフローで明示する。独自の意味や制約のないデータまで小さな型に分ける必要はない。

`function_parameter_count` は標準設定で警告閾値5、エラー閾値8、デフォルト引数はカウント対象外。initializerも対象外である。依存の多さは警告件数だけでは評価できない。

**組み合わせる技術：** Introduce Parameter Object、Value Object、SRP、関心の分離。

**レビュー観点：** 引数の見た目を減らしただけか、意味のある情報構造を定義したか。

> 引数の数ではなく、情報の意味を見る。

### 05. 分岐が多いときは振る舞いの入口を見直す

関連ルール：`cyclomatic_complexity`、`function_body_length`

**改善前**

```swift
func execute(action: UserAction) async throws {
    switch action {
    case .register:
        try await registerUser()
        router.showHome()
    case .update:
        try await updateUser()
        router.showCompletion()
    case .delete:
        try await deleteUser()
        router.showLogin()
    }
}
```

**表面的な改善**

```swift
func execute(action: UserAction) async throws {
    switch action {
    case .register: try await register()
    case .update: try await update()
    case .delete: try await delete()
    }
}
```

詳細は隠れたが、呼び出し側がすでに知っている処理の種類を再判定している。

**構造的な改善**

```swift
func register() async throws {
    try await registerUserUseCase.execute()
    router.showHome()
}

func update() async throws {
    try await updateUserUseCase.execute()
    router.showCompletion()
}

func delete() async throws {
    try await deleteUserUseCase.execute()
    router.showLogin()
}
```

Presenterの同期Inputから対応する処理を起動するなど、呼び出し元が振る舞いを直接選ぶ構造にする。エラーやTask管理は呼び出し境界で扱う。

外部イベントのDispatcherやenumによる状態描画など、振り分けそのものが責務ならswitchは適切である。分岐が多いという理由だけで多態化やStrategyの導入を求めない。

**組み合わせる技術：** SRP、OCP、意図を表現するインターフェース、必要に応じたCommand/Strategy。

**レビュー観点：** 呼び出し元がすでに判断したことを、呼び出し先で再判定していないか。

> 分岐の数ではなく、判断の責務を見る。

### 06. デフォルト引数やBoolフラグに隠れた責務を見直す

関連ルール：`discouraged_default_parameter`、`function_parameter_count`、`cyclomatic_complexity`、`reduce_boolean`

**改善前**

```swift
func fetchUser(
    forceRefresh: Bool = false,
    showIndicator: Bool = true,
    saveCache: Bool = true
) async throws -> User {
    // フラグごとに分岐
}
```

**表面的な改善：** デフォルト値を削除する、またはフラグを一つの設定structへ移す。呼び出し側の負担や分岐の意味は解消されない。

**構造的な改善**

```swift
protocol UserRepositoryProtocol {
    func get() async throws -> User
    func refresh() async throws -> User
}
```

```swift
// Presenterの処理
func refresh() async throws {
    router.showIndicator()
    defer { router.hideIndicator() }

    let user = try await refreshUserUseCase.execute()
    updateViewState(user)
}
```

通常取得と更新を独立した振る舞いとして扱い、キャッシュ保存は要件に応じてRepository等の適切な責務で決定する。呼び出し元が保存可否を選択する必要があるなら、その選択は消さずに意味のある型や操作で表現する。

デフォルト引数自体は悪ではない。生成時の依存注入や、自然な既定値を表す場合には有効である。

**組み合わせる技術：** Flag Argumentの見直し、肯定的な命名、SRP、意図を表現するAPI。

**レビュー観点：** フラグの組み合わせに要件上成立しないものはないか。実装の都合を利用者に要求していないか。

> 処理の種類が増えたとき、引数を増やす前に振る舞いを見直す。

### 07. 強制アンラップは生成時の不変条件を疑う

関連ルール：`force_unwrapping`、`implicitly_unwrapped_optional`

**改善前**

```swift
final class LoginPresenter {
    var loginUseCase: LoginUseCaseProtocol?

    func login() async throws {
        try await loginUseCase!.execute()
    }
}
```

**表面的な改善**

```swift
func login() async throws {
    guard let loginUseCase else { return }
    try await loginUseCase.execute()
}
```

クラッシュは回避できるが、依存が未設定のときにログインが何もせず終了する。

**構造的な改善**

```swift
final class LoginPresenter {
    private let loginUseCase: LoginUseCaseProtocol

    init(loginUseCase: LoginUseCaseProtocol) {
        self.loginUseCase = loginUseCase
    }

    func login() async throws {
        try await loginUseCase.execute()
    }
}
```

Assembler等で依存を用意してから生成する。要件上欠損が成立する値や、OSのライフサイクルによって後から設定される値はOptionalとして正しく扱う。

**組み合わせる技術：** Constructor Injection、不変条件、Design by Contract、アクセス制御。

**レビュー観点：** このOptionalは要件上必要か、生成方法の都合によるものか。

> 存在確認を増やすのではなく、存在が保証される構造を作る。

### 08. 強制キャストは型情報が失われた境界を疑う

関連ルール：`force_cast`、`prefer_type_checking`

**改善前**

```swift
protocol RepositoryProtocol {
    func get() async throws -> Any
}

func loadUser() async throws {
    let result = try await repository.get()
    updateView(result as! User)
}
```

**表面的な改善**

```swift
let result = try await repository.get()
guard let user = result as? User else { return }
updateView(user)
```

クラッシュは避けられるが、型の不一致によって何も起こらない可能性がある。

**構造的な改善**

```swift
protocol UserRepositoryProtocol {
    func get() async throws -> User
}

func loadUser() async throws {
    let user = try await userRepository.get()
    updateView(user)
}
```

外部SDKで型情報が失われる場合は、境界で変換する。

```swift
func getUser() async throws -> User {
    let result = try await sdk.fetchUser()

    guard let sdkUser = result as? SDKUser else {
        throw UserError.invalidResponse
    }

    return sdkUser.toWrap()
}
```

外部仕様の不確実性をWrapper等で扱い、内側には型安全なデータを返す。異種データを扱う仕様ではenumやジェネリクス等も検討する。

**組み合わせる技術：** 型安全性、Adapter、Anti-Corruption Layer、エラー伝播。

**レビュー観点：** このキャストは外部仕様に必要か、自分たちの汎用化によって生まれたものか。

> 型情報を失ってから取り戻すより、最初から型情報を維持する。

### 09. マジックナンバーから業務知識の所在を見直す

関連ルール：`no_magic_numbers`、`identifier_name`

**改善前**

```swift
func updateCart(_ cart: Cart) {
    if cart.totalPrice >= 5000 {
        showFreeShippingMessage()
    }
}

func purchase(_ cart: Cart) {
    if cart.totalPrice >= 5000 {
        applyFreeShipping()
    }
}
```

**表面的な改善**

```swift
enum Constants {
    static let freeShippingThreshold = 5_000
}
```

数値の重複はなくなるが、送料無料の判定が複数箇所に残る。会員ランクなどの条件が増えると複数箇所の変更が必要になる。

**構造的な改善**

```swift
struct ShippingPolicy {
    private let freeShippingThreshold = 5_000

    func qualifiesForFreeShipping(totalPrice: Int) -> Bool {
        totalPrice >= freeShippingThreshold
    }
}
```

```swift
if shippingPolicy.qualifiesForFreeShipping(
    totalPrice: cart.totalPrice
) {
    showFreeShippingMessage()
}
```

購入時にも同じ業務ルールを利用する。ただし、同じ数値でも変更理由が異なるなら別の定数・判断として扱う。送料の確定がサーバの責務であれば、アプリの判定を最終的な根拠にしない。

**組み合わせる技術：** DRY、カプセル化、Domain Model、Policy。

**レビュー観点：** 共通化したのは値か、同一の業務知識か。

> 値に名前を付けるだけでなく、値が持つ意味と責務を考える。

### 10. OptionalやBoolが増えるときは状態をモデル化する

関連ルール：`discouraged_optional_boolean`、`discouraged_optional_collection`、`large_tuple`

**改善前**

```swift
struct UserListState {
    var isLoading: Bool
    var isSuccess: Bool?
    var users: [User]?
    var error: Error?
}
```

読み込み中で成功済み、かつエラーも存在するなど、要件上不正な組み合わせが作れる。

**表面的な改善**

```swift
struct UserListState {
    var isLoading = false
    var isSuccess = false
    var users: [User] = []
    var error: Error?
}
```

Optionalは減ったが、未取得と取得済み0件などを区別するための判定が必要になる。

**構造的な改善**

```swift
enum UserListState {
    case idle
    case loading
    case loaded([User])
    case failed(Error)
}
```

```swift
func render(_ state: UserListState) {
    switch state {
    case .idle:
        showInitialView()
    case .loading:
        showIndicator()
    case .loaded(let users):
        showUsers(users)
    case .failed(let error):
        showError(error)
    }
}
```

状態と必要なデータを一体にする。排他的な状態はenumで、独立して同時に成立する状態は別の軸で表現する。既存データを表示しながら再取得する要件では、表示データと読み込み状態を分けるなどの工夫が必要である。enumにしただけでは状態遷移の正当性までは保証されない。

**組み合わせる技術：** State Modeling、型安全性、不変条件。

**レビュー観点：** 要件に存在しない状態を作れるか。未取得、空、失敗を区別する必要はあるか。

> 不正な状態を判定するより、不正な状態を作れない構造にする。

### 11. 未使用の引数からインターフェースを見直す

関連ルール：`unused_parameter`、`unused_declaration`、`function_parameter_count`

**改善前**

```swift
protocol AnalyticsServiceProtocol {
    func send(
        event: AnalyticsEvent,
        userId: String,
        screenName: String,
        itemId: String?
    )
}

struct ScreenAnalyticsService: AnalyticsServiceProtocol {
    func send(
        event: AnalyticsEvent,
        userId: String,
        screenName: String,
        itemId: String?
    ) {
        sdk.sendScreenView(name: screenName)
    }
}
```

**表面的な改善**

```swift
func send(
    event _: AnalyticsEvent,
    userId _: String,
    screenName: String,
    itemId _: String?
) {
    sdk.sendScreenView(name: screenName)
}
```

利用側に不要な情報を渡させる構造は変わっていない。

**構造的な改善**

```swift
protocol ScreenAnalyticsProtocol {
    func sendScreenView(screenName: String)
}

protocol PurchaseAnalyticsProtocol {
    func sendPurchase(userId: String, itemId: String)
}
```

一つの実装が両方に準拠してもよい。操作ごとに必要な情報を要求する。共通のイベント送信自体が必要な場合は、関連値を持つenumでイベントを型安全に表現する選択肢もある。

OSのdelegate等の変更できないインターフェースでは、`_` による未使用の明示が適切である。

**組み合わせる技術：** ISP（インターフェース分離の原則）、SRP、型安全なAPI設計。

**レビュー観点：** 利用側が実際には使用しない情報を用意する必要はないか。

> 実装を共有することと、インターフェースを共有することは別である。

### 12. エラーを握り潰す前に異常系の責務を定める

関連ルール：`unhandled_throwing_task`、`force_try`、`unneeded_throws_rethrows`

**改善前**

```swift
func didTapLoginButton() {
    Task {
        try await loginUseCase.execute()
        router.showHome()
    }
}
```

**表面的な改善**

```swift
Task {
    try? await loginUseCase.execute()
    router.showHome()
}
```

失敗してもホーム画面に遷移してしまう。エラーを隠しただけである。

**構造的な改善**

```swift
@MainActor
func didTapLoginButton() {
    Task {
        await login()
    }
}

@MainActor
private func login() async {
    router.showIndicator()
    defer { router.hideIndicator() }

    do {
        try await loginUseCase.execute()
        try Task.checkCancellation()
        router.showHome()
    } catch is CancellationError {
        // キャンセル時は画面遷移しない
    } catch {
        guard !Task.isCancelled else { return }
        router.showErrorDialog(error)
    }
}
```

UseCaseは失敗をthrowで伝え、Presenterは表示・遷移の責務として異常系を処理する。開始と終了を同じスコープに閉じ込め、早期returnやthrow時にもdeferを実行する。

この例ではUI処理をMainActorに閉じている。実際の実装ではTaskの保持、キャンセルの伝播、画面破棄時の動作、多重実行防止、インジケータ表示順も定める。`try?` は失敗を無視してよいという要件が明確な場合には使用できる。

**組み合わせる技術：** async/await、throw、defer、Guard Clause、Taskライフサイクル管理、SRP。

**レビュー観点：** エラーが発生しなくなったのか、見えなくなっただけなのか。

> エラーを消すのではなく、エラーを扱う責務を決める。

### 13. weakを付ける前に所有関係を考える

関連ルール：`weak_delegate`、`class_delegate_protocol`、`unowned_variable_capture`

**改善前**

```swift
final class LocationService {
    var delegate: LocationServiceDelegate?
}

final class MapPresenter: LocationServiceDelegate {
    private let service: LocationService

    init(service: LocationService) {
        self.service = service
        service.delegate = self
    }

    func didUpdateLocation(_ location: Location) {
        // 位置情報を扱う
    }
}
```

互いに強参照しているため、外部からの保持がなくなっても解放されない。

**表面的な改善：** 循環参照が見つかるたびにweakを付ける。

**構造的な改善**

```swift
protocol LocationServiceDelegate: AnyObject {
    func didUpdateLocation(_ location: Location)
}

final class LocationService {
    weak var delegate: LocationServiceDelegate?
}
```

```text
ViewController / Flow
    └─ strong → Presenter
                    └─ strong → Service
                       ← weak ──┘
```

この構成ではViewControllerまたはFlowがPresenterを保持し、PresenterがServiceを保持する。Serviceは通知先であるPresenterを所有する必要がない。weakを付けるという修正自体は同じだが、保持する主体と解放されるタイミングを説明できることが重要である。

複数画面で共有するServiceならFlow単位で所有するなど、ライフサイクルに合わせて検討する。購読解除やTaskキャンセルも所有関係と合わせて設計する。

**組み合わせる技術：** ARC、所有関係、ライフサイクル管理、スコープ管理。

**レビュー観点：** weakによって必要なインスタンスが早く解放されないか。画面やFlowの終了時に不要な保持が残らないか。

> 参照関係を作る前に、所有関係を決める。

### 14. privateにするだけでなく操作する権限を限定する

関連ルール：`private_subject`、`private_swiftui_state`、`private_outlet`、`private_over_fileprivate`

**改善前**

```swift
final class LoginPresenter {
    let output = PassthroughSubject<ViewState, Never>()
}

// Viewから状態を直接変更できる
presenter.output.send(.loading)
```

**表面的な改善**

```swift
final class LoginPresenter {
    private let subject = PassthroughSubject<ViewState, Never>()

    func send(_ state: ViewState) {
        subject.send(state)
    }
}
```

Subjectはprivateになったが、任意の状態を外部から送信できるという問題は残っている。

**構造的な改善**

```swift
final class LoginPresenter {
    private let subject = PassthroughSubject<ViewState, Never>()

    var output: AnyPublisher<ViewState, Never> {
        subject.eraseToAnyPublisher()
    }

    func didTapLoginButton() {
        update(.loading)
        // ログイン処理を起動する
    }

    private func update(_ state: ViewState) {
        subject.send(state)
    }
}
```

Viewは起きたイベントを通知し、Presenterが状態変更を判断する。Viewに公開するのは購読と操作イベントの入口であり、状態更新権限ではない。最新状態の保持や再購読時の通知が必要ならCurrentValueSubject等を検討する。

**組み合わせる技術：** カプセル化、ISP、一方向データフロー、イベント駆動。

**レビュー観点：** privateにした後、同じ操作権限を別の公開funcとして提供していないか。

> 知る権限と変える権限を同じにしない。

### 15. ファイルの長さではなく変更理由の数を見る

関連ルール：`file_length`、`type_body_length`、`no_grouping_extension`

**改善前**

```swift
final class WebViewController: UIViewController {
    // Viewの構築
    // WebViewの設定
    // リクエストヘッダー生成
    // UserAgent設定
    // JavaScriptメッセージの解析
    // 認証処理
    // 画面遷移
}
```

**表面的な改善**

```text
WebViewController.swift
WebViewController+Configuration.swift
WebViewController+RequestHeader.swift
WebViewController+ScriptMessage.swift
WebViewController+Authentication.swift
WebViewController+Navigation.swift
```

ファイルは短くなるが、一つの型がすべてを担当することに変わりはない。

**根本原因：** UI、通信、外部インターフェース、認証、画面フローといった独立した変更理由が一つの型に集中している。

**構造的な改善例（LighthouseVIPER）**

| 型・レイヤー | 担当する責務 |
| --- | --- |
| ViewController | UI構築、表示、イベント通知 |
| Presenter | 画面の処理フロー、ViewStateの更新 |
| UseCase | 認証、業務ルールに基づく個別の振る舞い |
| Router | 画面遷移、ダイアログ等 |
| Service / Wrapper | WebView設定・OS/SDK連携、外部形式の変換 |
| Repository | データの取得・保存 |
| Assembler | インスタンス生成・依存関係の結線 |

例えばJavaScriptメッセージの変換はWrapperに閉じ込め、Presenterはアプリ内の意味を表すイベントを受け取る。WKWebViewの同一インスタンスをViewとWrapperで扱う必要がある場合は、Assemblerで生成・結線し、画面またはFlowに合わせて所有関係を定義する。OSやSDKの型をDomainに流さない。

すべての設定処理にUseCaseを作る必要はない。純粋なUI構築や外部APIへの単純な適合処理は、それぞれの適切なレイヤーに配置する。protocol準拠や同一責務の整理にextensionを使うことは有効である。

**組み合わせる技術：** SRP、DIP、関心の分離、合成、Clean Architecture。

**レビュー観点：** ファイルを分けただけか、独立して変更・検証できる責務を分離したか。

> 物理的な分割と、論理的な責務分離を混同しない。

### 16. 条件判定の重複から業務知識と行動を分離する

関連ルール：`duplicate_conditions`、`identical_operands`、`cyclomatic_complexity`

**改善前**

```swift
func updateView(_ user: User) {
    if user.isRegistered, user.isEmailVerified, !user.isSuspended {
        showPurchaseButton()
    }
}

func purchase(_ user: User) throws {
    guard user.isRegistered, user.isEmailVerified, !user.isSuspended else {
        throw PurchaseError.notAllowed
    }

    executePurchase()
}
```

**表面的な改善**

```swift
func checkUser(_ user: User) -> Bool {
    user.isRegistered && user.isEmailVerified && !user.isSuspended
}
```

重複は減るが何の判断か分からない。配置先も曖昧である。

**構造的な改善**

```swift
struct User {
    let isRegistered: Bool
    let isEmailVerified: Bool
    let isSuspended: Bool

    var canPurchase: Bool {
        isRegistered && isEmailVerified && !isSuspended
    }
}
```

```swift
func updateView(_ user: User) {
    if user.canPurchase {
        showPurchaseButton()
    }
}

func purchase(_ user: User) throws {
    guard user.canPurchase else {
        throw PurchaseError.notAllowed
    }

    executePurchase()
}
```

判定の意味を一箇所に持たせる一方、その判定結果をどう扱うかは各処理の責務とする。表示条件にはif、購入の成立条件にはguardを用いる。条件が商品や在庫など複数のEntityに依存するならPolicyやUseCaseに配置する。購入の最終的な権限確認は必要に応じてサーバでも行う。

条件式が同じでも異なる業務ルールなら共通化しない。なお、`duplicate_conditions` は関数をまたぐ業務知識の重複を検出するものではない。

**組み合わせる技術：** DRY、Domain Model、カプセル化、前提条件と実行条件の区別。

**レビュー観点：** 同じ記述だから共通化したのか、同じ業務知識だから共通化したのか。

> 判断する責務と、判断結果に基づいて行動する責務を分ける。

### 17. テストが複雑なときは事後条件を見直す

関連ルール：`xct_specific_matcher`、`large_tuple`、`empty_xctest_method`

**改善前**

```swift
// UseCaseのインターフェース
func execute() async -> (user: User?, error: Error?)
```

```swift
func testLogin() async {
    let result = await sut.execute()

    XCTAssertTrue(result.user != nil)
    XCTAssertTrue(result.error == nil)
}
```

**表面的な改善**

```swift
XCTAssertNotNil(result.user)
XCTAssertNil(result.error)
```

適切なアサーションを選択することには意味がある。しかし成功と失敗が排他的な要件であれば、両方nil、両方非nilという状態を表現できるインターフェース自体に問題がある。

**構造的な改善**

```swift
func execute() async throws -> User
```

```swift
func testLoginReturnsAuthenticatedUser() async throws {
    // Arrange: 正しい認証情報を準備する
    let user = try await sut.execute()

    XCTAssertEqual(user.id, expectedUserID)
}

func testLoginThrowsWhenCredentialsAreInvalid() async {
    // Arrange: 外部境界のMockを認証失敗に設定する
    do {
        _ = try await sut.execute()
        XCTFail("認証エラーが返されるべき")
    } catch LoginError.invalidCredentials {
        // 期待するエラー
    } catch {
        XCTFail("想定外のエラー: \(error)")
    }
}
```

正常終了時にUserが存在するという事後条件を型で表現する。成功時と失敗時を別々のテストとして検証する。Resultが適するAPIでは `Result<User, Error>` も選択肢となる。失敗を伴う部分成功などが要件上存在する場合は、その状態を明示的にモデル化する。

**組み合わせる技術：** Design by Contract、TDD、型安全性、Arrange/Act/Assert、適切なアサーション。

**レビュー観点：** テストで毎回確認している条件を、型や契約で保証できないか。

> テストが複雑になったときは、テスト対象の設計も疑う。

### 18. 標準APIの選択から処理目的を見直す

関連ルール：`first_where`、`contains_over_filter_count`、`contains_over_filter_is_empty`、`sorted_first_last`、`empty_count`

| 目的 | 遠回りな記述 | 意図を表す記述 |
| --- | --- | --- |
| 存在確認 | `users.filter { $0.isActive }.count > 0` | `users.contains(where: { $0.isActive })` |
| 最初の要素 | `users.filter { $0.isActive }.first` | `users.first(where: { $0.isActive })` |
| 最小値 | `prices.sorted().first` | `prices.min()` |
| 空であるか | `users.count == 0` | `users.isEmpty` |

標準APIがその目的を表す場合は積極的に使う。通常の配列で存在確認だけを行うなら、全件抽出や中間配列生成は不要である。

さらに、業務上の検索条件が複数箇所で使用されるなら、その意味に名前を付ける。純粋なデータ変換はチェーンで記述してもよいが、異なる責務や副作用を伴う処理まで一つのチェーンに押し込まない。処理順序、評価回数、副作用が変わっても問題ないかを確認する。

**組み合わせる技術：** 意図を表現するAPI選択、短絡評価、命名、抽象度の統一。

**レビュー観点：** 処理の実現手段ではなく、処理の目的を読めるか。

> 便利なAPIを使うのではなく、意図に合うAPIを使う。

## 4. 警告から設計上の問題を読み取る早見表

表面的な対応が常に悪いわけではない。適切な対応かどうかは根本原因によって判断する。

| SwiftLintルール | 表面的な対応例 | 疑うべき問題 |
| --- | --- | --- |
| `trailing_comma` | 末尾にカンマを付ける | 項目の独立性、変更差分 |
| `vertical_whitespace` | 空行を削除する | 意味単位の構成 |
| `function_body_length` | 関数を適当に分割する | 抽象度・責務の混在 |
| `closure_body_length` | 別のクロージャに分ける | コールバックと処理詳細の混在 |
| `file_length` | extensionを別ファイルにする | 型への責務の集中 |
| `type_body_length` | 宣言をextensionへ移す | 変更理由の混在 |
| `function_parameter_count` | 全引数をstructに入れる | 情報構造・責務の不備 |
| `large_tuple` | 同じ要素のstructを作る | 意味のあるデータモデルの不在 |
| `cyclomatic_complexity` | guardにする、分岐を移す | 判断責務・異なる振る舞いの集約 |
| `nesting` | 入れ子の型を外に出す | 型の所属や関係の不明瞭さ |
| `line_length` | 適当な位置で改行する | 意味単位や抽象度の不統一 |
| `identifier_name` | 名前を長くする | 概念の意味や責務の不明瞭さ |
| `force_unwrapping` | guardにする | 不変条件の不備 |
| `force_cast` | as?にする | 型情報の喪失 |
| `force_try` | try?にする | 異常系の責務の不備 |
| `implicitly_unwrapped_optional` | Optionalにする | 生成時の成立条件の不備 |
| `discouraged_optional_boolean` | Boolに初期値を与える | 状態モデルの不備 |
| `discouraged_optional_collection` | 空配列に置き換える | 未取得と取得済みの混同 |
| `discouraged_default_parameter` | デフォルト値を削除する | 操作の種類や選択条件の混在 |
| `no_magic_numbers` | Constantsに集約する | 業務知識の分散 |
| `unused_parameter` | _にする | 過剰なインターフェース |
| `unused_declaration` | disableする | 不要な実装の残存 |
| `unused_import` | importを削除する | 不要な依存関係 |
| `private_subject` | Subjectをprivateにする | 状態更新権限の不備 |
| `private_outlet` | Outletをprivateにする | Viewの責務への介入 |
| `weak_delegate` | weakにする | 所有関係の不備 |
| `unhandled_throwing_task` | try?にする | Taskの終了・失敗の管理責務 |
| `async_without_await` | asyncを削除する | 非同期インターフェースの設計 |
| `notification_center_detachment` | 解除処理を追加する | 購読のライフサイクル |
| `duplicate_conditions` | 条件式を共通化する | 判断責務の整理 |
| `xct_specific_matcher` | アサーションを変更する | テストの意図や事後条件 |
| `blanket_disable_command` | disable範囲を狭くする | 品質上の例外管理 |
| `superfluous_disable_command` | disableを削除する | 不要になった例外設定 |

## 5. コーディング・レビューの判断基準

### 必ず確認すること

- [ ] 警告が発生した原因を説明できるか。
- [ ] 警告の解消自体が目的になっていないか。
- [ ] 処理の目的と責務が名前や構造から読み取れるか。
- [ ] 本来不要なOptional、型変換、条件判定、フラグを生み出していないか。
- [ ] 処理の概要と詳細の抽象度が揃っているか。
- [ ] 条件の支配範囲と中断範囲が一致しているか。
- [ ] 呼び出し元に実装の都合を押し付けていないか。
- [ ] 依存関係、公開範囲、所有関係が明確になっているか。
- [ ] 過剰な抽象化・共通化・クラス分割を行っていないか。
- [ ] 改善前後で必要な振る舞いが維持されているか。
- [ ] 改善によって、変更やテストの影響範囲が適切に限定されたか。
- [ ] 問題が存在する抽象レベルで改善しているか。

### 警告への対応方針

1. 既存の実装と要件を確認する。テストで確認できる振る舞いは改善前に確認する。
2. 最小限の適切な改善方法を選ぶ。大きな構造変更は費用対効果と影響範囲を確認する。
3. 改善前後の動作、ビルド、テスト、SwiftLintの結果を確認する。
4. 対応が困難な警告を無理に解消しない。残す場合は理由を記録し、必要な改善をPBIとして管理する。
5. errorの一時的なdisableが必要な場合は、チームの承認・運用ルールに従い、理由、対象範囲、改善PBIを明示する。広範囲な無効化を避け、不要になったdisableは削除する。

```swift
// 一時的な例外の記載例（実際のPBI番号に置き換える）
// TODO: PBI-123 外部仕様変更後に型安全な変換へ移行する。
// swiftlint:disable:next force_cast
let value = legacySDK.value as! ExpectedType
```

上記は例外の記録形式を示すだけの例であり、強制キャストの安全性や例外の妥当性を保証するものではない。実際には不一致時の影響と回避策を必ず検討する。

### 自己レビューの記載例（人間・AI共通）

```text
対象ルール：force_unwrapping
発生箇所：LoginPresenter.login()
根本原因：必須依存をOptionalとして後から設定している。
改善方法：Constructor Injectionで必須依存を受け取る。
改善の根拠：生成時点でUseCaseの存在を保証できる。
影響範囲：AssemblerとテストのPresenter生成箇所。
確認項目：正常系、異常系、依存の差し替え、ビルド、Lint。
残課題：なし（検証結果に応じて記載する）。
```

## 6. 学習・実践課題

| 課題 | 確認するスキル |
| --- | --- |
| 事例02で通知を行わないケースのテストを書く | 前提条件・実行条件、中断範囲、回帰防止 |
| 事例04でUI制御のフラグを削除する際の移行方針を説明する | 責務分離、呼び出し側の要件確認 |
| 事例10に既存データ表示中の再取得を追加する | 状態の排他性と独立性の判断 |
| 事例12のTaskをキャンセル可能にし、多重実行を防ぐ | 非同期処理・ライフサイクル |
| 事例15のWebView連携処理を適切な責務に配置する | SRP、DIP、外部境界、テスト容易性 |
| 実プロジェクトの警告を一つ選び、表面的な修正と構造的な改善を比較する | 根本原因の説明、費用対効果、自己レビュー |

評価は知識と実践を区別する。知識評価ではルールの意味や原則を説明できること、実践評価では要件と制約に合わせて改善方法を選び、振る舞いの維持を確認できることを重視する。

## 7. 関連する原則・参考資料

- SwiftLint公式：[Rule Directory](https://realm.github.io/SwiftLint/rule-directory.html) / [設定・利用方法](https://realm.github.io/SwiftLint/)
- 個別ルール：[Function Parameter Count](https://realm.github.io/SwiftLint/function_parameter_count.html)、[Cyclomatic Complexity](https://realm.github.io/SwiftLint/cyclomatic_complexity.html)、[Unhandled Throwing Task](https://realm.github.io/SwiftLint/unhandled_throwing_task.html)、[Unused Parameter](https://realm.github.io/SwiftLint/unused_parameter.html)、[Private Combine Subject](https://realm.github.io/SwiftLint/private_subject.html)
- 『リーダブルコード』：意図の表現、命名、制御フロー、コードの構造。
- 『Clean Code』：小さな関数、抽象度、エラー処理、責務。
- 『リファクタリング』：Extract Function、Introduce Parameter Object、Decompose Conditional等。
- 『プリンシパル オブ プログラミング』：SLAP、凝集度、結合度、各種設計原則。
- 『Clean Architecture』：変更理由による責務分離、依存関係、境界。
- Design by Contract：事前条件・事後条件・不変条件。

本教材の格言・分類・コード例はこれらの考え方を実践向けに整理したものであり、書籍からの直接引用ではない。

## 8. 最後に

警告を解消する方法だけを覚えるのではなく、警告からコードを見直す技術を身につける。

> 行数ではなく、責務の数を見る。
>
> 引数の数ではなく、情報の意味を見る。
>
> 分岐の数ではなく、判断の責務を見る。
>
> Optionalの数ではなく、状態の成立条件を見る。
>
> アクセス修飾子ではなく、操作する権限を見る。
>
> 参照関係ではなく、所有関係を見る。
>
> エラーの有無ではなく、エラーを扱う責務を見る。

**SwiftLintに従うためにコードを書くのではなく、安全・明瞭・簡素なコードを書くためにSwiftLintを活用する。**
