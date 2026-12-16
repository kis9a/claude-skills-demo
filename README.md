# claude-skills-demo

Claude Code の Agent Skills（`.claude/skills/`）と GitHub Actions を組み合わせて、GitHub Issue からバグ修正 PR までを自動で作るデモです。対象は小さな Go パッケージ `pkg/calc` で、`Sum()` にわざと off-by-one バグを入れてあります。Issue に `bug` ラベルを付けると Claude Code が起動し、プロンプト「Issueを解決してください」から `issue-fix` スキルを選んで、Issue の分析、修正、テスト、PR 作成まで進めます。

## 流れ

```mermaid
flowchart LR
    A[Issue に bug ラベルを付ける] --> B[GitHub Actions<br/>claude-issue-auto-fix.yml]
    B --> C[Claude Code<br/>claude-code-action]
    C --> D[issue-fix スキルを選ぶ]
    D --> E[修正と go test]
    E --> F[ブランチ作成と PR]
```

## 実行結果の例

実際に動かしたときの Issue と PR が残っています。

- Issue: [#1 sum() が末尾要素を合計に含めない](https://github.com/kis9a/claude-skills-demo/issues/1)（`bug` ラベル付き）
- PR: [#2 fix(calc): Sum() 関数が末尾要素を合計に含めない問題を修正](https://github.com/kis9a/claude-skills-demo/pull/2)（作成者 `app/claude`、ブランチ `fix/sum-last-element-issue-1`）

PR #2 の変更点:

- `pkg/calc/sum.go`: ループ条件を `i < len(nums)-1` から `i < len(nums)` に修正
- `CHANGELOG.md`: 修正内容を追記
- PR 本文: 概要、変更内容、根本原因、影響範囲、テスト結果（`go test ./pkg/calc -v` の全件 PASS）、ロールバック手順

この PR ではテストファイルは追加・変更されておらず、既存のテストで修正を確かめています。PR はマージしていないため、`main` のバグはそのまま残っています。

## スキル一覧

`.claude/skills/<name>/SKILL.md` に定義しています。どのスキルを使うかは、依頼内容をもとに Claude Code が自分で選びます。

| スキル | 内容 |
|---|---|
| `issue-fix` | Issue の分析、再現テストの追加、最小限の修正、`CHANGELOG.md` 更新、ブランチ・コミット・PR 作成までを一通り行う |
| `pr-description` | `git diff` から PR 本文（Summary / Changes / Test Results / Impact Analysis など）を作る。`issue-fix/templates/pr_template.md` があればそれを使う |
| `test-generator` | 正常系・境界値・異常系のテストケースを足してカバレッジを上げる |
| `code-review` | `go vet` / `go fmt -l` とレビュー観点（正確性・性能・Go イディオム・セキュリティ）で重要度別のレポートを作る |
| `refactor` | 振る舞いを変えずに整理する。前後で `go test ./...` を実行して機能が変わっていないことを確かめる |
| `doc-generator` | GoDoc コメント、`Example` テスト、README の API 節、`CHANGELOG.md` を作成・更新する |
| `benchmark-analyzer` | Go ベンチマークを作成・実行し（`-benchmem`）、ns/op・B/op・allocs/op をもとにボトルネックと改善案をまとめる |

## ワークフロー

どちらも `anthropics/claude-code-action@fc4013af386ecc44b387ef2931c8d5f7c268b44e`（skills 対応版のコミット）、モデル `claude-sonnet-4-5-20250929`、`--permission-mode bypassPermissions` で動きます。

### Issue Auto-Fix（`.github/workflows/claude-issue-auto-fix.yml`）

| 項目 | 内容 |
|---|---|
| トリガー | `issues: labeled`。付いたラベルが `bug` のときだけジョブを実行 |
| プロンプト | `Issueを解決してください。Issue: #<番号>` |
| 最大ターン数 | 30 |
| permissions | `contents: write`, `pull-requests: write`, `issues: write`, `id-token: write` |
| シークレット | `CLAUDE_CODE_OAUTH_TOKEN` |

### PR Comment（`.github/workflows/claude-pr-comment.yml`）

| 項目 | 内容 |
|---|---|
| トリガー | `issue_comment: created` / `pull_request_review_comment: created` で、本文に `@claude` を含むもの |
| 最大ターン数 | 20 |
| permissions | `contents: write`, `pull-requests: write`, `issues: write`, `id-token: write` |
| シークレット | `CLAUDE_CODE_OAUTH_TOKEN` |
| 実行後 | 成功・失敗と Actions の実行 URL を PR にコメントする |

YAML に入っているセキュリティ対策:

- PR のコメントだけを対象にする（`github.event.issue.pull_request` で判定し、Issue のコメントでは動かない）
- コメントした人の権限を `getCollaboratorPermissionLevel` で調べ、`write` か `admin` でなければ実行せず、その旨を PR にコメントする
- `@claude` 以降のテキストから改行を取り除き、500 文字で切る。空のときは「このPRをレビューしてください」を使う
- プロンプトに「`pkg/calc` パッケージのみを対象」「テストを実行して既存機能を壊していないか確認」「セキュリティ上の問題は指摘」という制約を付ける

### `.claude/workflows/claude-pr-fix.yml`

同じ Issue 自動修正を別の書き方にした例です（`claude-code-action@v1` を使い、プロンプトは「Open状態のbug Issueを修正してPRを作成してください。」、`GH_TOKEN` を環境変数に渡す）。`.github/workflows/` の外に置いているので、GitHub Actions としては実行されません。

## 試し方

1. このリポジトリを fork する。fork では Actions と Issues が初期状態で無効になっていることがあるので、Settings で有効にする
2. 認証を設定する。次のどちらか
   - Claude Code のターミナルで `/install-github-app` を実行する（GitHub App とシークレットが設定される）
   - リポジトリの Secrets に `CLAUDE_CODE_OAUTH_TOKEN` を手動で登録する
3. Issue を自動修正する場合
   - `Sum()` のバグについて Issue を作る（例: 「`Sum([]int{1, 2, 3})` が 6 ではなく 3 を返す」。書き方は [#1](https://github.com/kis9a/claude-skills-demo/issues/1) を参考に）
   - その Issue に `bug` ラベルを付ける
   - Actions タブで `Claude Issue Auto-Fix` の実行を確認し、作られた PR を見る
4. PR から依頼する場合
   - write 以上の権限を持つアカウントで、PR に `@claude テストを追加してください` のようにコメントする

## ローカルでの確認

Go 1.25 以上が必要です（`go.mod` は `go 1.25.1`）。

```bash
go test ./...                       # 全テスト
go test -v ./pkg/calc               # 詳細出力
go test ./pkg/calc -run TestSumBasic
go build ./...
```

`main` では意図的なバグがあるため、`go test ./...` は失敗します。

```
--- FAIL: TestSumBasic (0.00s)
    sum_test.go:7: want 6, got 3
--- FAIL: TestSumMixed (0.00s)
    sum_test.go:19: want 9, got 7
FAIL
```

`TestSumEmpty`（`Sum(nil)` が 0）は通ります。

## 意図的なバグ

`pkg/calc/sum.go` の `Sum()` は、ループ条件が `i < len(nums)-1` になっているため最後の要素を足しません。自動修正のデモ用にわざと残しているので、`main` では直していません。

## ディレクトリ構成

```
.
├── .claude/
│   ├── skills/                       # Agent Skills（7 種）
│   │   ├── issue-fix/
│   │   │   ├── SKILL.md
│   │   │   └── templates/pr_template.md
│   │   ├── pr-description/SKILL.md
│   │   ├── test-generator/SKILL.md
│   │   ├── code-review/SKILL.md
│   │   ├── refactor/SKILL.md
│   │   ├── doc-generator/SKILL.md
│   │   └── benchmark-analyzer/SKILL.md
│   └── workflows/claude-pr-fix.yml   # 別実装の例（Actions としては実行されない）
├── .github/workflows/
│   ├── claude-issue-auto-fix.yml     # bug ラベル → 自動修正 PR
│   └── claude-pr-comment.yml         # PR の @claude コメントで実行
├── pkg/calc/
│   ├── sum.go                        # Sum()（意図的なバグあり）
│   └── sum_test.go
├── CHANGELOG.md
├── CLAUDE.md                         # Claude Code 向けのプロジェクト説明
└── go.mod
```
