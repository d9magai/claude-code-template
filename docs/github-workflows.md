# GitHub Actions ワークフロー設定

このドキュメントでは、`.github/workflows` ディレクトリに配置されている GitHub Actions ワークフローの設定内容について説明します。

このリポジトリには [Claude Code Action](https://github.com/anthropics/claude-code-action) を利用した以下の3つのワークフローが定義されています。

- [`claude.yml`](#claudeyml) — Issue/PRコメントでの `@claude` メンションに応答するワークフロー
- [`claude-code-review.yml`](#claude-code-reviewyml) — プルリクエストの自動コードレビューを行うワークフロー
- [`issue-triage.yml`](#issue-triageyml) — Issue作成時に自動でラベルを付与するワークフロー

## 前提条件

いずれのワークフローも `anthropics/claude-code-action@v1` を利用しており、認証のために以下のリポジトリシークレットが必要です。

| シークレット名 | 説明 |
| --- | --- |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude Code Action が Claude API を呼び出すためのOAuthトークン |

シークレットは GitHub リポジトリの `Settings > Secrets and variables > Actions` から登録します。

## `claude.yml`

Issue や プルリクエストのコメント・レビュー本文に `@claude` が含まれる場合に起動し、そのコメント内容に従って Claude Code がタスクを実行するワークフローです。

### トリガー (`on`)

| イベント | 種別 | 説明 |
| --- | --- | --- |
| `issue_comment` | `created` | Issue/PRへのコメント作成時 |
| `pull_request_review_comment` | `created` | PRのレビューコメント作成時 |
| `issues` | `opened`, `assigned` | Issueの作成時・アサイン時 |
| `pull_request_review` | `submitted` | PRレビューの送信時 |

### 実行条件 (`if`)

ジョブは、コメントやレビュー本文、Issueの本文・タイトルのいずれかに `@claude` という文字列が含まれる場合にのみ実行されます。

### 権限 (`permissions`)

| 権限 | レベル | 用途 |
| --- | --- | --- |
| `contents` | `read` | リポジトリ内容の読み取り |
| `pull-requests` | `read` | PR情報の読み取り |
| `issues` | `read` | Issue情報の読み取り |
| `id-token` | `write` | OIDC認証用トークンの発行 |
| `actions` | `read` | PR上のCI結果の読み取り（Claudeが参照するために必要） |

### ステップ

1. `actions/checkout@v6` でリポジトリをチェックアウト（`fetch-depth: 1`）
2. `anthropics/claude-code-action@v1` を実行し、`claude_code_oauth_token` で認証

### カスタマイズ可能な設定項目

- `additional_permissions`: Claude が参照できる追加権限（デフォルトで `actions: read` が設定済み、PR上のCI結果を読み取るために利用）
- `prompt`: Claude に渡す固定プロンプト（未指定の場合、`@claude` を含むコメント内容がそのまま指示として使われる）
- `claude_args`: 許可するツールなど、Claude Code の挙動を細かく設定するための追加引数（例: `--allowed-tools Bash(gh pr *)`）

詳細は [claude-code-action の usage ドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) または [Claude Code CLI リファレンス](https://code.claude.com/docs/en/cli-reference) を参照してください。

## `claude-code-review.yml`

プルリクエストの作成・更新時に、Claude Code による自動コードレビューを実行するワークフローです。

### トリガー (`on`)

| イベント | 種別 |
| --- | --- |
| `pull_request` | `opened`, `synchronize`, `ready_for_review`, `reopened` |

コメントアウトされている `paths` フィルタを有効にすることで、特定のファイル（例: `src/**/*.ts` など）が変更された場合のみレビューを実行するよう限定できます。

### 実行条件（オプション）

コメントアウトされた `if` 条件を有効にすることで、PR作成者でフィルタリングできます（例: 外部コントリビューターや初回コントリビューターのPRのみレビュー対象にする等）。

### 権限 (`permissions`)

| 権限 | レベル | 用途 |
| --- | --- | --- |
| `contents` | `read` | リポジトリ内容の読み取り |
| `pull-requests` | `write` | レビュー結果(インラインコメント)をPRに投稿するために必要 |
| `id-token` | `write` | OIDC認証用トークンの発行 |

### ステップ

1. `actions/checkout@v6` でリポジトリをチェックアウト（`fetch-depth: 1`）
2. `anthropics/claude-code-action@v1` を実行し、直接プロンプトでPRをレビュー

### 設定内容

- `prompt`: レビュー観点(コード品質・バグ・セキュリティ・パフォーマンス)を直接指示し、`gh pr comment`(全体コメント)と`mcp__github_inline_comment__create_inline_comment`(インラインコメント)で結果を投稿するよう指示。レビューコメントは日本語で出力するよう指示している(不要な場合はプロンプトから該当行を削除する)
- `claude_args`: `--allowedTools "mcp__github_inline_comment__create_inline_comment,Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*)"` でコメント投稿に必要なツールのみを許可

**注意:** 公式の `code-review@claude-code-plugins` プラグイン(`/code-review:code-review`)は、レビュー自体は実行されるもののセッションの最終ターンが `TodoWrite` になり結果が空文字列になってしまい、PRへの投稿が行われない既知の不具合がある([anthropics/claude-code-action#1087](https://github.com/anthropics/claude-code-action/issues/1087)、2026年7月時点でOpen)。この問題を避けるため、プラグインを使わず直接プロンプトを指示する方式にしている。

詳細は [claude-code-action の usage ドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) または [Claude Code CLI リファレンス](https://code.claude.com/docs/en/cli-reference) を参照してください。

## `issue-triage.yml`

Issue作成時に、内容を分析して既存のラベルを自動で付与するワークフローです。`.claude/commands/label-issue.md`(カスタムスラッシュコマンド)と`scripts/gh.sh`・`scripts/edit-issue-labels.sh`(許可コマンドを限定した`gh` CLIラッパー)に依存しています。

### トリガー (`on`)

| イベント | 種別 |
| --- | --- |
| `issues` | `opened` |

### 権限 (`permissions`)

| 権限 | レベル | 用途 |
| --- | --- | --- |
| `contents` | `read` | リポジトリ内容の読み取り |
| `issues` | `write` | ラベルの付与 |

### ステップ

1. `actions/checkout@v6` でリポジトリをチェックアウト（`fetch-depth: 1`）
2. `scripts/gh.sh`・`scripts/edit-issue-labels.sh` に実行権限を付与
3. `anthropics/claude-code-action@v1` を実行し、`/label-issue` コマンドでラベルを分析・付与

### 設定内容

- `prompt`: `/label-issue REPO: ${{ github.repository }} ISSUE_NUMBER: ${{ github.event.issue.number }}` を実行
- `allowed_non_write_users: "*"`: リポジトリへの書き込み権限を持たない外部ユーザーが作成したIssueでも実行されるようにする設定
- `.claude/commands/label-issue.md` の `allowed-tools` frontmatterで、`scripts/gh.sh`・`scripts/edit-issue-labels.sh` のみ実行を許可している(スコープを絞った `gh` CLIラッパー経由でのみ操作させることで、任意のGitHub操作を許可しない設計)

**注意:** `.claude/commands/` ディレクトリ名や配下のファイルパスを変更する場合、`/label-issue` の解決に失敗し、Claude Codeが一度も呼び出されないまま(`num_turns: 0`)ワークフローが正常終了してしまうことがある。動作しない場合はまずディレクトリ・ファイルパスが正確に一致しているか確認すること。

詳細は [claude-code-action の usage ドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) または [Claude Code CLI リファレンス](https://code.claude.com/docs/en/cli-reference) を参照してください。
