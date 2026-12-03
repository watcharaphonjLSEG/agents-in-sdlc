---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェント ページ][agents-page]もそのひとつです。ミッション コントロールから、開いている pull request (PR) に関連するエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を与えたりできます。

このレッスンでは、次の内容を学習します。

- エージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに指示を加え、機能を追加するよう依頼する。

## シナリオ

ハイコントラスト モードの作成をエージェントに割り当てた後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているところなので、ハイコントラストに加えてライトモードも実装するようエージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスクの一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような内容があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - タスクを完了するためにさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の進捗状況や作業方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更されたファイルを確認して、作業を監視できます。

## cloud agent の作業を調整する

実行中のタスクを確認したので、ハイコントラスト モードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラスト モードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで、数分間セッションを確認します。次のようなメッセージが表示されたら作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のエージェント タスクの画面で、Steer active session while Copilot is working ダイアログが強調表示されているスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に組み込むことを確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行している手順を完了した後、新しい依頼を作業に取り入れます。

この作業にも数分かかります。待っている間に、ここまでに学習した内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。ミッション コントロールを使うと、進行中および完了したタスクを追跡し、実行された作業をレビューし、進行中のタスクに追加の指示を送れます。

次の内容を学びました。

- ミッション コントロールとエージェント ページを使って、cloud agent のタスクを監視した。
- 進行中のセッションに機能追加を依頼した。

Copilot がアクセシビリティ機能を実装している間に、次は作成された pull request を[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
