---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数のファイルを変更し、テストを実行する必要があります。開発者は通常、必要なファイルを探し、変更を加え、テストを実行し、問題を修正し、変更漏れがあればさらに対応します。この作業は何度も繰り返されることがあります。

このような作業に役立つのが Copilot エージェントモードです。

Copilot エージェントモードは、IDE でより自律的に作業するよう設計されています。開発者と同様に、まず既存のプロジェクト構造を調べ、必要な更新を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。エージェントモードを使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途向けです。エージェントモードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent はチームメンバーのように非同期で動作し、Issue やプル リクエストを通じてやり取りします。

この演習では、次の内容を学びます。

- Copilot エージェントモードでプロジェクトを調べ、関連ファイルを見つけ、複数の変更を調整する。
- GitHub Copilot エージェントモードで UI とデータレイヤーにまたがる新機能を実装する。
- Copilot が生成した変更とテストをレビューしてからコードベースにマージする。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習で publishers ヘルパーを追加しました。ここでは、Copilot エージェントモードを使って残りのデータレイヤー、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを調べて、現在の機能を確認します。

Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示します。Astro アプリはビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照するため、独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな動作は標準 DOM API を使う小さなスコープ付き Astro `<script>` で追加します。

### Web サイトを起動する

`npm run dev` タスクを使うと、単一の Astro 開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習を終えた後なので、`main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を示すメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、次の主な機能を確認します。

- **ホームページ**: ボードゲームの一覧、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

Web サイトの初期実装は動作しますが、さらに機能を追加します。テンプレートからプロジェクトをセットアップすると、Issue のバックログも自動的に作成されています。GitHub Copilot に項目を表示させましょう。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。エージェントモードは、複数ファイルにまたがる変更を計画して実装し、ターミナルコマンドやツールも実行できます。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップを作成するときに Claude Sonnet 4.5 を使用したため、手順にも記載しています。提案の一貫性を高め、学習しやすくすることを目的としていますが、LLM は確率的に動作するため、表示される提案が異なることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使うことがありますが、タスクは同様に完了できます。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての Issue を一覧表示するコマンドの実行を許可するため、**Continue** を選択します。
5. 生成された Issue 一覧を確認します。

Copilot がユーザーに最も役立つと考える項目を基準に、優先順位も付けていることを確認します。

## 指示ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える指示ファイルを確認します。この演習では、Web サイトに機能を追加するときの方法を説明する [ユーザー インターフェイス (UI) 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使用します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などのファイル種類に関するリンクが含まれます。

> [!TIP]
> 指示ファイルから、他の指示ファイルとプロジェクト内のファイルの両方を参照できます。パスは指示ファイルからの相対パスです。これにより、ガイダンスを再利用し、大きな指示を小さなファイルに分割して、Copilot に参照先や例を示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 つの変更が必要です。

- データレイヤー (`src/lib/`) にフィルター処理を追加または調整する。
- フィルターの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

コードをマージする前にテストが成功する必要があります。Copilot エージェントモードにこれらの作業を依頼します。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI 指示ファイルを追加します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. 関連するバックログ Issue の要件に基づいて機能を実装するよう、次のプロンプトを Copilot に送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、対象となるファイルを探す様子を確認します。データレイヤーのヘルパー、UI、テストを見つけてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの更新、テストの実行などを行います。タスクやコードベースの複雑さによって数分かかることがあります。その間、エディターに **Keep** と **Undo** ボタンが表示される場合があります。作業中に選択する必要はありません。Copilot が完了すると、すべての変更に対して選択できるようになります。

7. Copilot から求められたら、テストを実行するため **Continue** を選択します。

   ![Copilot Chat でテストの実行を許可する画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、一部のテストが失敗したりすることがあります。Copilot はエラーを検出しなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードのセッション完了画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードをレビューすることは常に重要です。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

Copilot エージェントモードを使って Tailspin Toys の Web サイトに機能を追加しました。この演習では、次の内容を学びました。

- GitHub Copilot エージェントモードで UI とデータレイヤーにまたがる新機能を実装する。
- プロジェクトを調べ、関連ファイルを見つけて、複数の変更を調整する。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを作成します。

### 追加の演習 - ページングを実装する

ゲームの一覧が増えるとページングが必要になります。この演習で学んだことを使い、Copilot にページングを実装させてみましょう。次の点を検討します。

- 既存の指示ファイルを使うなど、現在のベストプラクティスに従う。
- ページサイズをユーザーが選べるようにするか、固定値にするかなど、ページング方式を決める。
- 希望する実装に必要なガイダンスをプロンプトに含める。
- Copilot にコンテキストを追加したり変更を依頼したりしながら反復する。これは Copilot を使う通常の作業です。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
