---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "絞り込み機能、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

絞り込み機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストが、1 つのブランチに保存されています。まとめてレビューし、pull request を開きましょう。星評価の pull request (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、絞り込み機能と品質ワークフロー全体を 1 つのセッションとブランチで進め、そのすべての作業をこの PR にまとめました。

このレッスンでは、次の内容を学習します。

- Agent Merge と、マージまでのライフサイクルを自動化する方法を学ぶ。
- 機能の PR 全体と検証の根拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

絞り込み機能のワークフロー全体を通じて、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys は、マージの承認を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request をマージするために必要な残りの作業を自動化します。有効にすると、アプリのセッションは pull request を読み、マージを妨げている問題 (失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースなど) に取り組み、GitHub が許可するとマージします。バックグラウンドで実行され、アプリの再起動後も続き、PR がマージされると自動的に停止します。

これまでは、自分で **Merge pull request** を選択してきました。Agent Merge に任せることもできますが、コードの編集やマージには明示的な許可が必要です。マージ権限を与える前に、許可される操作と作業内容をレビューしてください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したら、Agent Merge に PR のプロセスを任せます。

1. エージェント選択メニューで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンの項目を選択しただけでは開始されません。

Agent Merge のプロセスが始まります。次の作業を行います。

- タイトルと説明を含む pull request を作成する。
- Issue からセッションを開始した場合は、PR の説明本文で関連する Issue を参照する。
- ターゲット ブランチに対してリベースするか、マージ競合に対処する。
- CI を監視して、すべてのチェックが成功することを確認する。
- 他の開発者または Copilot code review からのフィードバックがないか PR を監視し、コメントを解決するために変更する。
- 必要に応じて、すべてが成功した後に PR を自動的にマージする。

すべてのチェックが成功したら、Agent Merge に PR もマージさせます。

5. マージを許可する前に、PR の差分と検証の根拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のように、マージを明示的に依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進行状況を確認し、報告されたブロッカーに対処します。続行する前に、PR の状態が **Merged** になっていることを確認してください。マージ権限が有効になっていることや、エージェントが動作中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行する前に、ブロッカーを解消してください。

## まとめと次のステップ

コードの生成やテスト、検証に加えて、pull request のプロセスも自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と、マージまでのライフサイクルを自動化する方法を学んだ。
- 機能の PR 全体と検証の根拠を確認した。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認した。

次は[既存のキャンバスを使い、トリアージ キャンバスを作成します][next-lesson]。エージェントと一緒に作業を確認、計画、視覚化する方法をさらに学びましょう。

## リソース

- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
