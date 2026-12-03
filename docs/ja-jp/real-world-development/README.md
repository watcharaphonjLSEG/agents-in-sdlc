---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用しましょう。変更を計画し、コードを作成し、動作をテストし、pull request をレビューし、エージェントを使って作業を管理する方法を段階的に学びます。

## シナリオ

あなたは、開発者向けテーマのボードゲーム・クラウドファンディングを提供する架空の会社、Tailspin Toys に入社したばかりの開発者です。チームのバックログは GitHub Issue として登録されており、すぐに取り組めます。カテゴリやページネーションによる絞り込みなどの機能開発に加えて、アクセシビリティやコーディング規約の改善も含まれています。

## 環境を選択する

GitHub Copilot は、普段の作業環境で利用できます。自分の開発方法に合った環境を選んでください。各ワークショップは個別のセットアップから始まり、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan モードと Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを扱います。

### [GitHub Copilot app][app]

デスクトップアプリでエージェントのセッションを並行して実行し、セッションモードを切り替え、キャンバスで共同作業し、GitHub Issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を案内し、進行状況を監視して、作成された pull request をレビューします。

### [Visual Studio Code][vscode]

GitHub Copilot を Visual Studio Code と GitHub Codespaces で使います。エディターを離れずに、Copilot Chat の agent mode、MCP サーバー、カスタムエージェントを利用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
