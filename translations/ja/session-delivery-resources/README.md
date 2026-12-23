# このセッションの実施方法

このセッションを実施していただきありがとうございます!

ワークショップを実施する前に、以下を行ってください：

1. このドキュメントと、含まれているすべてのリソースを最後までお読みください。
2. セッション実施の録画と、ワークショップ全体の手順を最初から最後まで説明する動画をご覧ください。
3. 2つのハンズオンラボを、ご自身のマシンで最初から最後まで実施してください **少なくとも1回** イベント前に。
4. Microsoft Foundry プロジェクト、モデルのデプロイ、クォータを確認してください。
5. 不明な点があれば、メンテナーにお問い合わせください。

---

## ファイルの概要

| リソース                      | リンク                                                                             | 説明                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| ワークショップのスライド資料           | [ワークショップ資料](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | 発表者ノートと埋め込みデモ動画を含む、このワークショップのプレゼンテーションスライド        |
| セッション実施の録画    | _メンテナーから提供予定_                                               | ワークショップの導入とスライド解説の録画                                              |
| ワークショップ全体の録画 | _メンテナーから提供予定_                                               | 受講者の視点から見た両方のラボの最初から最後までの録画                              |
| ワークショップのドキュメント        | [リポジトリ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | ソースリポジトリ、ラボの README、ステップごとのモジュール                                       |
| ラボ 01 - シングルエージェント         | [ラボ 01](../workshop/lab01-single-agent/README.md)                               | ハンズオンラボ：構築、テスト、デプロイする <em>経営幹部向けに説明する</em> ホスト型エージェント     |
| ラボ 02 - マルチエージェントワークフロー | [ラボ 02](../workshop/lab02-multi-agent/README.md)                                | 4つのエージェントで構成されるものを構築するハンズオンラボ： <em>履歴書と求人の適合度評価</em> ワークフロー                     |
| デモ 1：経営幹部向けエージェント             | [Lab01 エージェント](../../../workshop/lab01-single-agent/agent)                                              | ラボ 01 のデモ：技術用語を経営幹部向けの要約に変換                          |
| デモ 2：履歴書と求人の適合度評価 | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | ラボ 02 のデモ：履歴書と求人の適合度を評価し、推奨事項を生成する4エージェントのワークフロー     |

> **トレーナー向けの注意:** 録画が公開されたら、スライド資料と動画のリンクを追加します。それまでは、最新の資料についてメンテナーに連絡してください (を参照 [連絡先](#contacts)) してください。

---

## はじめに

このワークショップでは、開発者が AI エージェントを構築、テスト、デプロイする方法を学びます。デプロイ先は **Microsoft Foundry Agent Service** の <strong>ホスト型エージェント</strong> で、すべて VS Code から行います。使用するのは **Microsoft Foundry Toolkit** 拡張機能です。

このワークショップはいくつかのセクションで構成されており、スライド、 **ライブデモ2件**, と **ハンズオンラボ2件**.

### 所要時間

#### 全体の実施 (約2時間)

| 時間            | 説明                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | 導入：ホスト型エージェント、Foundry Agent Service、Toolkit         |
| 10:00 - 20:00   | デモ：経営幹部向けエージェントを最初から最後まで実演                                     |
| 20:00 - 60:00   | ラボ 01 - シングルエージェント (構築、ローカルでのテスト、デプロイ、プレイグラウンド)     |
| 60:00 - 110:00  | ラボ 02 - マルチエージェントワークフロー (履歴書と求人の適合度評価)         |
| 110:00 - 120:00 | まとめ、Q&A、継続学習のためのリソース                       |

#### 短縮版の実施 (約75分)

| 時間          | 説明                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | 導入と概要                                           |
| 10:00 - 20:00 | デモ：経営幹部向けエージェント                                        |
| 20:00 - 70:00 | ラボ 01 のみ (ラボ 02 は自分のペースで進めるよう参加者に案内)        |
| 70:00 - 75:00 | まとめとQ&A                                              |

### 準備

| リソース                       | リンク                                                                                          | 説明                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| ワークショップのドキュメント         | [リポジトリ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | ワークショップのドキュメントとソース                 |
| ラボ 01 の手順            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | ハンズオンラボ：シングルホスト型エージェント                 |
| ラボ 02 の手順            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | ハンズオンラボ：マルチエージェントワークフロー                |
| 前提条件チェックリスト        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | 必要なツール、アカウント、Azure アクセス        |
| ホスト型エージェントのクイックスタート (azd) | [学習](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | ホスト型エージェントをデプロイするための公式クイックスタート `azd` |
| ホスト型エージェントの利用可能なリージョン | [学習](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | ホスト型エージェントがサポートされるリージョン (プレビュー)     |

### トレーナーの前提条件

実施する前に、以下を準備してください：

- 以下を持つ **Azure サブスクリプション** リソースを作成する権限がある (リソースグループの所有者または共同作成者).
- 以下へのアクセス権 **Microsoft Foundry プロジェクト** 次の [ホスト型エージェントをサポートするリージョン](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- 次のモデルのクォータ **gpt-4.1** (または **gpt-4.1-mini**) が Foundry プロジェクトにあること。
- 以下のツールがインストールされていること：
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (任意)
  - Python 3.12 以降

次を実行してください： [ホスト型エージェントのクイックスタート `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) 実施前に少なくとも1回。この手順を済ませておけば、受講者が行き詰まったときに参照できる、動作確認済みの Foundry プロジェクト、モデルのデプロイ、Azure Container Registry が手元にあります。

---

## スライドの解説

資料はラボと同じ流れで構成されています。各セクションで話す内容の提案：

| セクション                     | 主なメッセージ                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| タイトルとアジェンダ            | ワークショップの全体像を、 *VS Code から Foundry へ* ポータルを切り替える必要がない流れとして説明します。                                |
| ホスト型エージェントを使う理由          | マネージドランタイム、ACR ベースのデプロイ、OpenAI 互換 `/responses` API、Foundry プロジェクトに限定        |
| アーキテクチャ図        | 次の内容を説明します： [README のアーキテクチャ](../README.md#architecture)：スキャフォールド、Inspector、ACR、Agent Service。   |
| ホスト型エージェントの構造   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - 各ファイルの役割。                              |
| ライブデモ：経営幹部向けエージェント  | VS Code に切り替え、 [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) デモを最初から最後まで実行します (を参照 [デモ 1](#demo-1-executive-agent)). |
| ライブデモ：履歴書と求人の適合度評価 | VS Code に切り替え、 [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4エージェントのデモ (を参照 [デモ 2](#demo-2-resume-to-job-fit-evaluator)). |
| ラボ 01 の概要                | 受講者に引き継ぎます。次の項目を案内してください： [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| マルチエージェントのパターン        | 逐次、並行、ハンドオフ。ラボ 02 開始前に概要を紹介します。                                           |
| ラボ 02 の概要                | 受講者に引き継ぎます。次の項目を案内してください： [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| まとめとリソース       | 継続学習のためのリンクは、次の [追加リソース](#additional-resources) セクションにあります。                      |

---

## デモ

実施内容にはライブデモが2件含まれます。それぞれに10分を割り当ててください。

| デモ | ラボ | ファイル | 紹介する内容 |
|------|-----|-------|--------------|
| 経営幹部向けエージェント | ラボ 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | シングルホスト型エージェント。技術用語を経営幹部向けの要約に変換 |
| 履歴書と求人の適合度評価 | ラボ 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4エージェントのオーケストレーション。履歴書と求人の適合度を評価し、推奨事項を生成 |

### デモ 1：経営幹部向けエージェント

スタンドアロンエージェント： [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). ラボ 01 の前に10分間のデモとして使用してください。

1. 開く [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) エージェント定義を確認します (システムプロンプト、モデル、フレームワーク).
2. `F5` を押して、ローカルで **Agent Inspector** を起動します。
3. 次のサンプルプロンプトを貼り付けます： [README](../README.md#see-it-in-action) そして経営幹部向けの要約が返されることを示します。
4. 次を表示します： [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) と [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) デプロイ成果物を説明するために。
5. デプロイの流れを実演します (Docker ビルド、ACR へのプッシュ、ホスト型エージェントの作成) 完了を待たずに。

### デモ 2：履歴書と求人の適合度評価

4エージェントのワークフロー： [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). ラボ 02 の前に10分間のデモとして使用してください。

1. 開く [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) 4つのエージェントが逐次オーケストレーションでどのように連携するかを示します。
2. `F5` を押して、マルチエージェント ワークフロー用の **Agent Inspector** を起動します。
3. Inspector のチャットに、短い求人情報と履歴書のサンプルを貼り付けます。
4. 4エージェントのパイプラインを順に説明します：履歴書パーサー、求人要件抽出器、適合度スコアラー、推奨事項の作成エージェント。
5. 各サブエージェントの出力が次のエージェントのコンテキストになる仕組みを示し、ハンドオフのパターンを強調します。
6. 次を表示します： [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) デモ 1 のシングルエージェント版と比較するため。

---

## 実施のヒント

- **早めに期待値を設定する.** ホスト型エージェントはプレビュー段階です。参加者がラボの途中で戸惑わないよう、リージョンの制限とクォータを最初に説明してください。
- **最初に前提条件のタスクを実行する.** 両方のラボには `Validate prerequisites` VS Code タスクが含まれています。コードを書く前に参加者に実行してもらってください。
- **Agent Inspector を表示したままにする.** 多くの「なるほど」という瞬間は、ローカルの `/responses` ラウンドトリップが動くのを学習者が目にしたときに生まれます。
- **バックアップ用のプロジェクトを用意する.** 受講者の Foundry プロジェクトがクォータ制限に達した場合、全員の進行を止めるのではなく、デプロイ手順用に事前構成済みのプロジェクトを共有してください。
- **参加者同士でペアを組ませる.** ラボ 02 の (マルチエージェント部分は、) パートナーとオーケストレーションについて話し合えると、取り組みやすくなります。
- **ドキュメントの各モジュールを区切りとして使う.** 各ラボの `docs/` フォルダーは番号付きのモジュールに分かれています。自然な中断ポイントとして活用してください。
- **ベースの Docker イメージを事前にプルする** 共有ラボマシンで実施し、レジストリのレート制限を回避してください。

---

## 実施中のトラブルシューティング

| 症状                                      | 最初に試すこと                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector が接続できない               | ポート `8088` が空いていて、 `Run Agent HTTP Server` タスクが実行中であることを確認してください。               |
| デバッガーがアタッチできない                     | ポート `5679` が空いていることを確認してください。もし `debugpy` がすでにバインドされている場合は、VS Code を再起動してください。                           |
| `azd up` 認証エラーで失敗する               | を実行し、 `az login` と `azd auth login`を確認して、正しいテナントが選択されていることを確かめてください。                              |
| ACR へのプッシュ中にデプロイが停止する                 | Docker Desktop が実行中で、ユーザーがレジストリの `AcrPush` を持っていることを確認してください。                              |
| モデルが 404 を返す / deployment-not-found     | のモデルデプロイ名は、 `agent.yaml` Foundry プロジェクト内のデプロイ名と一致している必要があります。              |
| ホスト型エージェントが次の状態で停止する `Provisioning`         | プロジェクトのリージョンが [ホスト型エージェントをサポートしていること](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) と、クォータが利用可能であることを確認してください。 |
| プレイグラウンドが 401 を返す                       | VS Code のアクティビティバーから Foundry 拡張機能に再認証してください。                                     |

詳しいガイダンスについては、各ラボにそれぞれ `08-troubleshooting.md` のドキュメントがあります。受講者にはそちらを案内してください：

- ラボ 01： [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- ラボ 02： [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## このセッションのカスタマイズ

対象者に合わせてワークショップを変更してかまいません。よくある変更例：

- **バックエンド開発者向け:** 次の内容に時間を多く割きます： `agent.yaml`、Docker、ACR。プレイグラウンドのデモは短縮します。
- **市民開発者向け:** スキャフォールディングには Foundry 拡張機能の UI を使い、CLI の手順を減らします。
- **60分の単一トラック枠:** 導入、デモ、ラボ 01 のみを実施します。
- **ワークショップ専用 (スライドなし) 形式:** 両方のラボのREADMEを開き、主な進行台本として使用してください。

ラボを拡張する場合は、ほかのトレーナーにも役立つよう、変更内容をPRでぜひコントリビュートしてください。

---

## 追加リソース

- [Microsoft Foundry のドキュメント](https://learn.microsoft.com/azure/ai-foundry/)
- [ホステッドエージェントの概要](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [クイックスタート：最初のホステッドエージェントをデプロイする (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [ホステッドエージェントをデプロイする (手順)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Visual Studio Code 用 Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## 連絡先

このセッションの実施について質問がある場合は、 [ワークショップのリポジトリ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) に issue を作成し、メンテナーにタグ付けしてください。

| 役割                | 名前           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| メンテナー / 連絡先| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->