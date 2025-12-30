---
name: "my-develop-power"
displayName: "My Development Power"
description: "統合開発支援パワー。Context7、Playwright、MarkItDown、Serenaを組み合わせて開発ワークフローを効率化します。"
keywords: ["context7", "playwright", "markitdown", "serena", "mcp", "development", "workflow", "browser", "automation", "開発", "ブラウザ自動化"]
author: "Developer"
---

# My Development Power

## Overview

複数のMCPサーバーを統合した包括的な開発支援パワーです。コンテキスト管理、ブラウザ自動化、ファイル変換、AI支援機能を組み合わせて、開発ワークフローを大幅に効率化できます。

## Available MCP Servers

### Context7 MCP Server
- **Server Name**: `context7`
- **Package**: `@upstash/context7-mcp`
- **Purpose**: コンテキスト管理とデータ保存
- **Features**: 開発中のコードやメモの保存、プロジェクト情報管理

### Playwright MCP Server
- **Server Name**: `playwright`
- **Package**: `@playwright/mcp@latest`
- **Purpose**: ブラウザ自動化とWebテスト
- **Features**: 
  - Webページの自動操作（クリック、入力、ナビゲーション）
  - スクリーンショット撮影
  - フォーム操作とファイルアップロード
  - PDF生成
  - E2Eテスト自動化

### MarkItDown MCP Server
- **Server Name**: `markitdown`
- **Package**: Docker版 `markitdown-mcp:latest`
- **Purpose**: ファイル形式変換
- **Features**: 
  - PDF、Word、Excel、PowerPointをMarkdownに変換
  - 画像からテキスト抽出
  - あらゆるファイル形式の統一的な処理

### Serena MCP Server
- **Server Name**: `serena`
- **Package**: `git+https://github.com/oraios/serena`
- **Purpose**: AI支援機能
- **Features**: 高度なAI機能とワークフロー支援

## Getting Started

このパワーを使用するには、以下のMCPサーバーが自動的に設定されます：

### 前提条件
- Node.js 18以上（Playwright用）
- Docker（MarkItDown用）
- Python/uv（Serena用）

### 基本的な使用方法

1. **コンテキスト管理（Context7）**
   - 開発中のコードやメモを保存
   - プロジェクト情報の管理
   - 履歴の確認と検索

2. **ブラウザ自動化（Playwright）**
   - Webアプリケーションのテスト
   - スクリーンショット撮影
   - データスクレイピング
   - フォーム操作の自動化

3. **ファイル変換（MarkItDown）**
   - ドキュメントのMarkdown変換
   - 複数ファイル形式の統一処理
   - テキスト抽出と構造化

4. **AI支援（Serena）**
   - 高度なワークフロー支援
   - インテリジェントな開発支援

## Common Workflows

### Workflow 1: Webアプリケーションテスト
```
1. Playwrightでブラウザを起動
2. テスト対象ページにナビゲート
3. フォーム入力やボタンクリックを自動化
4. スクリーンショットで結果確認
5. Context7にテスト結果を保存
```

### Workflow 2: ドキュメント処理
```
1. MarkItDownで各種ファイルをMarkdownに変換
2. Context7で変換結果を管理
3. Serenaで内容分析や要約生成
4. 統合されたドキュメントとして出力
```

### Workflow 3: 開発情報収集
```
1. Playwrightで技術サイトから情報収集
2. MarkItDownでPDFドキュメントを変換
3. Context7で収集した情報を整理
4. Serenaで分析と洞察生成
```

## Best Practices

- **Context7**: 定期的にコンテキストを整理し、プロジェクトごとに分類
- **Playwright**: ヘッドレスモードでパフォーマンス向上、適切な待機時間設定
- **MarkItDown**: 大きなファイルは事前にサイズ確認、バッチ処理で効率化
- **Serena**: 適切なプロンプト設計で精度向上

## Troubleshooting

### Context7 MCP接続エラー
- MCPサーバーが正常に起動しているか確認
- ネットワーク接続を確認
- 必要に応じてサーバーを再起動

### Playwright実行エラー
- ブラウザが正しくインストールされているか確認
- ヘッドレスモードでの実行を試行
- タイムアウト設定を調整

### MarkItDown変換エラー
- Dockerイメージが正しくビルドされているか確認
- ファイルパスとアクセス権限を確認
- サポートされているファイル形式か確認

### Serena接続エラー
- Python環境とuvが正しくインストールされているか確認
- GitHubリポジトリへのアクセス権限を確認
- 必要な依存関係がインストールされているか確認
