# Claude Code Github Actions を使って、コードレビューを行う

### 概要

- GitHub App 権限：Contents / Issues / Pull requests の Read & write（リポジトリ単位で付与）[docs.claude.com](https://docs.claude.com/en/docs/claude-code/github-actions)

- 認証情報：ANTHROPIC_API_KEY（GitHub Secrets 管理）[docs.claude.com](https://docs.claude.com/en/docs/claude-code/github-actions)

- GitHub Action 起動条件：issue_comment / pull_request_review_comment の created、コメント本文に @claude（trigger_phrase で変更可）

- GitHub Action 権限：contents: read, pull-requests: write, issues: write, actions: read（最小権限）

- GitHub Action 使用ツール：mcp__github__*（ci 版は不使用）

  `get_repository / get_pull_request / get_pull_request_diff / get_pull_request_files / create_pending_pull_request_review / add_comment_to_pending_review / submit_pending_pull_request_review / delete_pending_pull_request_review / github_comment__update_claude_comment`

### データフロー図

```mermaid

sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (PR)
    participant GA as GitHub Actions Runner
    participant Claude as Claude Code Action
    participant Anth as Anthropic API
    participant MCP as MCP GitHub (REST)

    Dev->>GH: 「@claude レビューして」
    GH-->>GA: webhook(issue_comment / pr_review_comment)
    GA->>GH: Checkout PR (event別 ref)
    GA->>Claude: Run anthropics/claude-code-action@v1（OWNER/REPO/PR_NUMBER を固定注入）
    Claude->>Anth: モデル推論（CLAUDE.md + prompt）
    Claude->>MCP: create_pending_pull_request_review
    MCP->>GH: 保留中レビュー作成 or 既存を再利用
    Claude->>MCP: get_pull_request_diff / get_pull_request_files
    loop 各指摘
      Claude->>MCP: add_comment_to_pending_review(path,line,body)
      MCP->>GH: インラインコメントを追加（pending）
    end
    Claude->>MCP: submit_pending_pull_request_review(event=COMMENT, body=summary)
    MCP->>GH: レビュー提出（公開）
    GH-->>Dev: インライン + まとめコメントが表示


```

### 必要なもの

- ClaudeCodeのAPI KEY
- GithubActionsのワークフロー
- コードレビュー観点（CLAUDE.md）

### コードレビュー観点（プロンプト）

- [CLAUDE.md ](https://github.com/ENEOS-SSAPP/ca-eneos-ss-be/blob/c755a6c694470f835c3279534c14be7070e379da/CLAUDE.md)を参照

