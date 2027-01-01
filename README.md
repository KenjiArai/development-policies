# Development Policies

2027-01-01 / Draft 1.4（Overview 0.14）

## 最初に読む資料

**[00 Overview — 開発ポリシー体系の全体方針](00_OVERVIEW.md)**

開発の目的、基本三原則、アーキテクチャの全体像、資料の役割と参照順を示す。人間・AI、学習段階を問わず共通の入口とする。

## 目的別の入口

| 目的 | 参照先 |
|---|---|
| 共通の行動原則 | [Communication Policy](principles/01_COMMUNICATION_POLICY.md) |
| 技術的な判断原則 | [Engineering Principles](principles/02_ENGINEERING_PRINCIPLES.md) |
| 日常の設計・実装・レビュー | [00 Overview の分野別参照先](00_OVERVIEW.md#52-分野別の参照先) |
| 実践事例から学ぶ | [ケーススタディ一覧](guidelines/CASE_INDEX.md) |
| 育成・学習 | [Learning Path](education/LEARNING_PATH.md) |
| 理論的根拠 | [References](knowledge/REFERENCES.md) |
| AI による作業 | [AI Workflow](ai/WORKFLOW.md) |
| 体系の管理・更新 | [Maintenance](MAINTENANCE.md) |

README は案内に限定する。全体方針は 00 Overview を原本とし、Principles / Policies は判断基準の原本、Guidelines は実践方法、Knowledge は比較例と出典、Education は学習の参照経路とする。

## Git / Skill として利用する

ポリシー本体を Git で管理し、配布用 ZIP をリポジトリへ蓄積しない。変更履歴の概要は [CHANGELOG](CHANGELOG.md) を参照する。

### このリポジトリ内で利用する

Codex のプロジェクト用 Skill を [development-policies](.agents/skills/development-policies/SKILL.md) として同梱している。リポジトリを開き、例えば「development-policies Skill に従って、この設計の妥当性を確認して」と依頼する。

### 別のプロジェクトから利用する

共通ポリシーを別の場所に clone し、対象プロジェクトまたはユーザーの Skill 配置先へ `development-policies` ディレクトリをコピーして利用できる。原本の場所を対象プロジェクトの AGENTS.md または環境変数 `DEVELOPMENT_POLICIES_ROOT` で指定する。例えば macOS / Linux では次のように設定する（パスは自身の環境に合わせる）。

```bash
export DEVELOPMENT_POLICIES_ROOT="$HOME/repos/development-policies"
mkdir -p "$HOME/.agents/skills"
cp -R "$DEVELOPMENT_POLICIES_ROOT/.agents/skills/development-policies" "$HOME/.agents/skills/"
```

既存の同名 Skill がある場合は、上書きする前に内容を確認する。Codex の実行環境から原本を読み取れることを確認する。原本の版はプロジェクトで合意したタグ・コミットに固定してもよい。Skill 本体は原本のコピーではなく参照の入口なので、規則の更新は共通ポリシー側で行う。別の実行環境へ持ち込む際も原本へのアクセスを確保する。

## ライセンス

[MIT License](LICENSE) — Copyright (c) 2027 Kenji Arai
