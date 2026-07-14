# claude-code-template

Claude Codeと一緒に開発を進めるためのテンプレートリポジトリです。新しいプロジェクトをこのリポジトリから始めることで、ドキュメント駆動の開発プロセスとGitHub Actions連携をすぐに使い始められます。

## このテンプレートが提供するもの

### 1. ドキュメント駆動の開発プロセス(`CLAUDE.md`)

`CLAUDE.md`に、以下の2種類のドキュメントを軸にした開発プロセスを定義しています。

- **永続的ドキュメント(`docs/`)**: プロダクト要求定義書・機能設計書・技術仕様書・リポジトリ構造定義書・開発ガイドライン・ユビキタス言語定義の6ファイル。アプリケーション全体の「何を作るか」「どう作るか」を定義する。見出し構成のみのテンプレート状態で用意されている
- **作業単位のドキュメント(`.steering/[YYYYMMDD]-[開発タイトル]/`)**: 個別の開発作業ごとに要求・設計・タスクリストを記録する。ディレクトリはまだ存在しないため、`CLAUDE.md`の手順に従って初回作業時に作成する

プロジェクトを始める際は、`CLAUDE.md`の「初回セットアップ時の手順」に従い、`docs/product-requirements.md`から順に中身を埋めていく。

### 2. Claude Code GitHub Actions連携(`.github/workflows/`)

| ワークフロー | 内容 |
| --- | --- |
| `claude.yml` | Issue/PRコメントでの`@claude`メンションに応答する |
| `claude-code-review.yml` | PR作成・更新時に自動でコードレビューを行い、インラインコメントを投稿する |
| `issue-triage.yml` | Issue作成時に内容を分析し、既存ラベルを自動で付与する(`.claude/commands/label-issue.md`, `scripts/gh.sh`, `scripts/edit-issue-labels.sh`に依存) |

詳細は[`docs/github-workflows.md`](docs/github-workflows.md)を参照してください。

### 3. devcontainer設定(`.devcontainer/`)

Node.js・GitHub CLIが使えるdevcontainer環境が構成済みです。

## セットアップ手順

1. このリポジトリをテンプレートとして新しいリポジトリを作成する
2. devcontainerで開く(自動で`post_create.sh`が実行され、Playwrightの依存パッケージがインストールされる)
3. GitHub Actionsを使う場合、リポジトリの `Settings > Secrets and variables > Actions` に `CLAUDE_CODE_OAUTH_TOKEN` シークレットを登録する
4. `CLAUDE.md`の「初回セットアップ時の手順」に従い、`docs/`配下のドキュメントを実際のプロダクトに合わせて記入する
