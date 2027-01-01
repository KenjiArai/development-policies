# Architecture — 研究ノート

検証中の設計仮説。確定規約ではない。[判断基準](../policies/03_ARCHITECTURE_RULES.md#s-7-1) を参照。

#### 7.1.1 表示構成と外部機能操作の分離（研究・検証中）

同じ外部 UI インスタンスを利用する場合、ViewController は ViewComponent を通じて表示構成に必要な要素のみを保持し、外部機能の操作は Presenter を起点とする処理経路から Wrapper に委ねる構成を候補とする。必要に応じて UseCase / Service を経由し、純粋な表示更新にまで不要な層を設けない。

- Safety: JavaScript との通信など外部境界を隔離し、操作契約と入力検証を明確にする。
- Clarity: ViewComponent は表示構成、Wrapper は外部機能操作、Assembler は生成・結線を担当する。
- Simplicity: 必要な型・契約に限定して同一インスタンスを注入し、不要な取得機構を追加しない。

例えば WebView では、iOS の WKScriptMessageHandler と Android の JavascriptInterface を外部通信境界として扱う案を検証する。登録・解除、保持と循環参照、スレッド、信頼できるコンテンツの範囲、入力検証、画面終了時の破棄、実際の SDK を用いた動作確認を検証対象とする。Wrapper の Mock によるテストだけで安全性を保証しない。

本節は確定規約ではなく設計仮説である。SDK ごとの制約と費用対効果を確認し、複数の事例で有効性を検証してから正式な設計パターンへの昇格を判断する。[Engineering Principles](../principles/02_ENGINEERING_PRINCIPLES.md) 8.8 を評価基準とする。
