---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、エージェントに焦点を当てた指示、ベストプラクティス、コーディングパターン、分野固有の知識を定義します。チームの専門知識を再利用可能なエージェントにまとめることで、WCAG 準拠を確認する[アクセシビリティ エージェント][wcag]、セキュア コーディングを確認するセキュリティ エージェント、一貫したテストパターンを守るテスト エージェントなどを作成できます。

カスタム エージェントは、プロジェクト内の `.github/agents` フォルダー、またはユーザー共通の `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter があり、その後にエージェントの動作、専門知識、指示を記載する Markdown プロンプトが続きます。

### カスタム エージェントとエージェント スキルの違い

カスタム エージェントと[エージェント スキル][agent-skills-concept]には一部共通点があります。どちらも主に Markdown ファイルで定義され、AI が作業を行う方法を指示します。最も分かりやすい違いは、**カスタム エージェントは作業者、スキルはツール**という点です。

カスタム エージェントは独自のコンテキスト ウィンドウを持ち、スキル (場合によっては他のエージェント) を調整して作業します。このラボのアクセシビリティ エージェントは、アクセシビリティ ガイドラインに照らしてサイトをレビューし、更新します。その作業の一部として、プル リクエスト ワークフロー スキルや、テストを実行・管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI を使うほかの作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のフィードバックによると、テキストと背景色のコントラストが不足し、現在のダークテーマを読みづらいと感じるユーザーがいます。このアクセシビリティの課題に対応するため、ユーザーが切り替えられるハイコントラストモードをデザイン チームが依頼しました。

アクセシビリティは重要なため、カスタム エージェントを使って機能をすばやく作成します。

この演習では、次の操作を行います。

- 既存のアクセシビリティ カスタム エージェントを確認する。
- Copilot Chat でアクセシビリティ エージェントを使用し、ハイコントラストモードを実装する。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ向けのカスタム エージェントは、すでに用意されています。内容を確認して、Copilot をガイドする方法を理解します。

Codespace に戻り、ターミナルを開いて、フィルター機能の PR とは分けてアクセシビリティの作業を行うため、新しい `main` ブランチから作業ブランチを作成します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを確認します。アクセシブルな Web サイトを生成する際の主な役割、アクセシビリティのベストプラクティス、HTML・CSS・JavaScript のコード例、よくある問題や誤りが記載されています。

## Copilot Chat でカスタム エージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント ドロップダウンには、`.github/agents` に定義したすべてのカスタム エージェントが表示されます。カスタム エージェントを選ぶと、その指示とツールを使うチャット セッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します (まだ選択されていない場合)。

   ![Chat ビューのエージェント選択を示す画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部にあるエージェント ドロップダウンを選択します。現在のエージェント名が表示されます。既定では **default** です。
3. 利用可能なエージェントから **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを確認し、プロジェクト ファイルを提案・編集します。変更は、ファイルパスと差分を含めてチャット内に表示されます。
6. 編集が追加されると、**Files changed** の表示が更新され、エージェントが変更したファイルを確認できます。

> [!NOTE]
> この作業には数分かかります。Copilot は Astro コンポーネント、CSS、関連するテストなど、リポジトリのファイルを実際に変更します。

次の演習では、作業中の内容を確認して指示を追加します。

## まとめと次のステップ

[GitHub Copilot のカスタム エージェント][custom-agents]は、特定のタスクや分野に合わせた AI アシスタントです。チームの専門知識や標準を再利用可能なエージェントにまとめ、Copilot が作業をより効果的に実行できるようにします。

このレッスンでは、次の内容を学びました。

- カスタム エージェントの定義方法を確認した。
- Copilot Chat のエージェントモードでカスタム エージェントを使った。

次は、[エージェントの作業を監視して指示を追加し][next-lesson]、変更を確認しながら同じセッションにライトモードを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの構成][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
