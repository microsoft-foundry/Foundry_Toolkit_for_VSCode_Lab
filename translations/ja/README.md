# Foundry Toolkit と Foundry Hosted Agents ワークショップ

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft%20Agent%20Framework-v1.1.0%2B-5E5ADB?logo=microsoft&logoColor=white)](https://learn.microsoft.com/agent-framework/)
[![Hosted Agents](https://img.shields.io/badge/Hosted%20Agents-Enabled-5E5ADB?logo=microsoft&logoColor=white)](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
[![Microsoft Foundry](https://img.shields.io/badge/Microsoft%20Foundry-Agent%20Service-0078D4?logo=microsoft&logoColor=white)](https://ai.azure.com/)
[![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-GPT--4.1-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/azure/ai-services/openai/)
[![Azure CLI](https://img.shields.io/badge/Azure%20CLI-Required-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/cli/azure/install-azure-cli)
[![Azure Developer CLI](https://img.shields.io/badge/azd-Required-0078D4?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
[![Docker](https://img.shields.io/badge/Docker-Optional-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Foundry Toolkit](https://img.shields.io/badge/Foundry%20Toolkit-VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
[![ライセンス](https://img.shields.io/badge/License-MIT-green.svg)](../../LICENSE)

AI エージェントを構築、テスト、デプロイする **Microsoft Foundry Agent Service** として **Hosted Agents** —すべて VS Code から **Microsoft Foundry 拡張機能** と **Foundry Toolkit**.

> **Hosted Agents は現在プレビュー段階です.** 利用可能なリージョンは限られています。こちらをご覧ください： [リージョンの提供状況](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).

> 各ラボ内の `agent/` フォルダーは <strong>自動的に作成されます</strong> その後、Foundry 拡張機能でコードをカスタマイズし、ローカルでテストしてデプロイします。

### 🌐 多言語サポート

#### GitHub Action によるサポート (自動更新、常に最新)

<!-- CO-OP TRANSLATOR LANGUAGES TABLE START -->
[アラビア語](../ar/README.md) | [ベンガル語](../bn/README.md) | [ブルガリア語](../bg/README.md) | [ビルマ語 (ミャンマー)](../my/README.md) | [中国語 (簡体字)](../zh-CN/README.md) | [中国語 (繁体字、香港)](../zh-HK/README.md) | [中国語 (繁体字、マカオ)](../zh-MO/README.md) | [中国語 (繁体字、台湾)](../zh-TW/README.md) | [クロアチア語](../hr/README.md) | [チェコ語](../cs/README.md) | [デンマーク語](../da/README.md) | [オランダ語](../nl/README.md) | [エストニア語](../et/README.md) | [フィンランド語](../fi/README.md) | [フランス語](../fr/README.md) | [ドイツ語](../de/README.md) | [ギリシャ語](../el/README.md) | [ヘブライ語](../he/README.md) | [ヒンディー語](../hi/README.md) | [ハンガリー語](../hu/README.md) | [インドネシア語](../id/README.md) | [イタリア語](../it/README.md) | [日本語](./README.md) | [カンナダ語](../kn/README.md) | [クメール語](../km/README.md) | [韓国語](../ko/README.md) | [リトアニア語](../lt/README.md) | [マレー語](../ms/README.md) | [マラヤーラム語](../ml/README.md) | [マラーティー語](../mr/README.md) | [ネパール語](../ne/README.md) | [ナイジェリア・ピジン語](../pcm/README.md) | [ノルウェー語](../no/README.md) | [ペルシア語 (ファルシー語)](../fa/README.md) | [ポーランド語](../pl/README.md) | [ポルトガル語 (ブラジル)](../pt-BR/README.md) | [ポルトガル語 (ポルトガル)](../pt-PT/README.md) | [パンジャーブ語 (グルムキー文字)](../pa/README.md) | [ルーマニア語](../ro/README.md) | [ロシア語](../ru/README.md) | [セルビア語 (キリル文字)](../sr/README.md) | [スロバキア語](../sk/README.md) | [スロベニア語](../sl/README.md) | [スペイン語](../es/README.md) | [スワヒリ語](../sw/README.md) | [スウェーデン語](../sv/README.md) | [タガログ語 (フィリピン語)](../tl/README.md) | [タミル語](../ta/README.md) | [テルグ語](../te/README.md) | [タイ語](../th/README.md) | [トルコ語](../tr/README.md) | [ウクライナ語](../uk/README.md) | [ウルドゥー語](../ur/README.md) | [ベトナム語](../vi/README.md)

> **ローカルにクローンする場合?**
>
> このリポジトリには50以上の言語翻訳が含まれており、ダウンロードサイズが大幅に増加します。翻訳を除外してクローンするには、スパースチェックアウトを使用します：
>
> **Bash / macOS / Linux:**
> ```bash
> git clone --filter=blob:none --sparse https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
> cd Foundry_Toolkit_for_VSCode_Lab
> git sparse-checkout set --no-cone '/*' '!translations' '!translated_images'
> ```
>
> **CMD (Windows):**
> ```cmd
> git clone --filter=blob:none --sparse https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
> cd Foundry_Toolkit_for_VSCode_Lab
> git sparse-checkout set --no-cone "/*" "!translations" "!translated_images"
> ```
>
> これで、ダウンロード時間を大幅に短縮しながら、コースの完了に必要なものをすべて取得できます。
<!-- CO-OP TRANSLATOR LANGUAGES TABLE END -->

---

## アーキテクチャ

```mermaid
flowchart TB
    subgraph Local["Local Development (VS Code)"]
        direction TB
        FE["Microsoft Foundry
        Extension"]
        FoundryToolkit["Foundry Toolkit
        Extension"]
        Scaffold["Scaffolded Agent Code
        (main.py · agent.yaml · Dockerfile)"]
        Inspector["Agent Inspector
        (Local Testing)"]
        FE -- "Create New
        Hosted Agent" --> Scaffold
        Scaffold -- "F5 Debug" --> Inspector
        FoundryToolkit -.- Inspector
    end

    subgraph Cloud["Microsoft Foundry"]
        direction TB
        ACR["Azure Container
        Registry"]
        AgentService["Foundry Agent Service
        (Hosted Agent Runtime)"]
        Model["Azure OpenAI
        (gpt-4.1 / gpt-4.1-mini)"]
        Playground["Foundry Playground
        & VS Code Playground"]
        ACR --> AgentService
        AgentService -- "/responses API" --> Model
        AgentService --> Playground
    end

    Scaffold -- "Deploy
    (Docker build + push)" --> ACR
    Inspector -- "POST /responses
    (localhost:8088)" --> Scaffold
    Playground -- "Test prompts" --> AgentService

    style Local fill:#f0f4ff,stroke:#4a6cf7,stroke-width:2px
    style Cloud fill:#fff4e6,stroke:#f59e0b,stroke-width:2px
```

**フロー:** Foundry 拡張機能がエージェントのひな形を作成 → コードと指示をカスタマイズ → Agent Inspector でローカルテスト → Foundry にデプロイ (Docker イメージを ACR にプッシュ) → Playground で確認。

---

## 作成するもの

| ラボ | 説明 | 状態 |
|-----|-------------|--------|
| **ラボ 01 - シングルエージェント** | を作成し、 **"「エグゼクティブ向けにわかりやすく説明」エージェント**, ローカルでテストして、Foundry にデプロイします | ✅ 利用可能 |
| **ラボ 02 - マルチエージェントワークフロー** | を作成し、 **"履歴書と求人の適合度評価エージェント"** - 4つのエージェントが連携して履歴書の適合度を評価し、学習ロードマップを作成します | ✅ 利用可能 |

---

## エグゼクティブエージェントの紹介

このワークショップでは、 **"「エグゼクティブ向けにわかりやすく説明」エージェント** を作成します。難解な技術用語を、落ち着いた役員会向けの要約に変換するAIエージェントです。正直なところ、経営幹部は誰も「v3.2で導入された同期呼び出しによるスレッドプールの枯渇」なんて聞きたくありません。

完璧に仕上げた事後分析が、こんな反応を返されるインシデントが何度か続いた後、私はこのエージェントを作りました： *"それで……サイトはダウンしてるの？?"*

### 仕組み

技術的な状況を入力すると、エグゼクティブ向けの要約を返します。箇条書き3つ、専門用語なし、スタックトレースなし、存在意義を問う不安もなし。要するに、 <strong>何が起きたか</strong>, <strong>ビジネスへの影響</strong>, と <strong>次のステップ</strong>.

### 実際の動作を見る

**あなたの入力:**
> 「v3.2で導入された同期呼び出しによるスレッドプールの枯渇が原因で、API のレイテンシが増加しました。」

**エージェントの回答:**

> **エグゼクティブサマリー:**
> - **何が起きたか:** 最新リリース後、システムの動作が遅くなりました。
> - **ビジネスへの影響:** 一部のユーザーがサービス利用時に遅延を経験しました。
> - **次のステップ:** 変更はロールバックされ、再デプロイ前に修正を準備しています。

### このエージェントを選ぶ理由

これは単純明快な単一目的のエージェントです。複雑なツールチェーンに煩わされず、ホステッドエージェントのワークフローを最初から最後まで学ぶのに最適です。正直なところ、どのエンジニアリングチームにもこうしたエージェントが役立ちます。

---

## ワークショップの構成

```
📂 Foundry_Toolkit_for_VSCode_Lab/
├── 📄 README.md                      ← You are here
└── 📂 workshop/
    ├── 📂 lab01-single-agent/        ← Full lab: docs + agent code
    │   ├── README.md                 ← Hands-on lab instructions
    │   ├── 📂 docs/                  ← Step-by-step tutorial modules
    │   │   ├── 00-prerequisites.md
    │   │   ├── 01-setup.md
    │   │   ├── 02-create-hosted-agent.md
    │   │   ├── 03-configure-and-code.md
    │   │   ├── 04-test-locally.md
    │   │   ├── 05-deploy-to-foundry.md
    │   │   ├── 06-verify-in-playground.md
    │   │   ├── 07-summary.md
    │   │   └── 08-troubleshooting.md
    │   └── 📂 agent/                 ← Reference solution (auto-scaffolded by Foundry extension)
    │       ├── agent.yaml
    │       ├── Dockerfile
    │       ├── main.py
    │       └── requirements.txt
    └── 📂 lab02-multi-agent/         ← Resume → Job Fit Evaluator
        ├── README.md                 ← Hands-on lab instructions (end-to-end)
        ├── 📂 docs/                  ← Step-by-step tutorial modules
        │   ├── 00-prerequisites.md
        │   ├── 01-understand-multi-agent.md
        │   ├── 02-scaffold-multi-agent.md
        │   ├── 03-configure-agents.md
        │   ├── 04-orchestration-patterns.md
        │   ├── 05-test-locally.md
        │   ├── 06-deploy-to-foundry.md
        │   ├── 07-verify-in-playground.md
        │   ├── 08-troubleshooting.md
        │   └── 09-summary.md
        └── 📂 PersonalCareerCopilot/ ← Reference solution (multi-agent workflow)
            ├── agent.yaml
            ├── Dockerfile
            ├── main.py
            └── requirements.txt
```

> **注:** 各ラボ内の `agent/` フォルダーは、 **Microsoft Foundry 拡張機能** をコマンドパレットから実行したときに生成するものです `Microsoft Foundry: Create a New Hosted Agent` 。その後、エージェントの指示、ツール、構成に合わせてファイルをカスタマイズします。ラボ 01 では、これを一から再現する方法を説明します。

---

## 始める

### 1. リポジトリをクローンする

```bash
git clone https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab.git
cd Foundry_Toolkit_for_VSCode_Lab
```

### 2. Python 仮想環境をセットアップする

```bash
python -m venv venv
```

有効化します：

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

### 3. 依存関係をインストールする

```bash
pip install -r workshop/lab01-single-agent/agent/requirements.txt
```

### 4. 環境変数を設定する

サンプルの `.env` ファイルを agent フォルダー内にコピーし、値を入力します：

```bash
cp workshop/lab01-single-agent/agent/.env.example workshop/lab01-single-agent/agent/.env
```

編集する `workshop/lab01-single-agent/agent/.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

### 5. ワークショップのラボに沿って進める

各ラボは独自のモジュールを含む、自己完結型です。まずは **ラボ 01** で基礎を学び、その後 **ラボ 02** でマルチエージェントのワークフローに進みましょう。

#### ラボ 01 - シングルエージェント ([詳細な手順](workshop/lab01-single-agent/README.md))

| # | モジュール | リンク |
|---|--------|------|
| 1 | 前提条件を確認する | [00-prerequisites.md](workshop/lab01-single-agent/docs/00-prerequisites.md) |
| 2 | Foundry Toolkit と Foundry 拡張機能をインストールする | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 3 | Foundry プロジェクトを作成する | [01-setup.md](workshop/lab01-single-agent/docs/01-setup.md) |
| 4 | ホステッドエージェントを作成する | [02-create-hosted-agent.md](workshop/lab01-single-agent/docs/02-create-hosted-agent.md) |
| 5 | 指示と環境を構成する | [03-configure-and-code.md](workshop/lab01-single-agent/docs/03-configure-and-code.md) |
| 6 | ローカルでテストする | [04-test-locally.md](workshop/lab01-single-agent/docs/04-test-locally.md) |
| 7 | Foundry にデプロイする | [05-deploy-to-foundry.md](workshop/lab01-single-agent/docs/05-deploy-to-foundry.md) |
| 8 | Playground で確認する | [06-verify-in-playground.md](workshop/lab01-single-agent/docs/06-verify-in-playground.md) |
| 9 | まとめと次のステップ | [07-summary.md](workshop/lab01-single-agent/docs/07-summary.md) |
| 10 | トラブルシューティング | [08-troubleshooting.md](workshop/lab01-single-agent/docs/08-troubleshooting.md) |

#### ラボ 02 - マルチエージェントワークフロー ([詳細な手順](workshop/lab02-multi-agent/README.md))

| # | モジュール | リンク |
|---|--------|------|
| 1 | 前提条件 (ラボ 02) | [00-prerequisites.md](workshop/lab02-multi-agent/docs/00-prerequisites.md) |
| 2 | マルチエージェントアーキテクチャを理解する | [01-understand-multi-agent.md](workshop/lab02-multi-agent/docs/01-understand-multi-agent.md) |
| 3 | マルチエージェントプロジェクトのひな形を作成する | [02-scaffold-multi-agent.md](workshop/lab02-multi-agent/docs/02-scaffold-multi-agent.md) |
| 4 | エージェントと環境を構成する | [03-configure-agents.md](workshop/lab02-multi-agent/docs/03-configure-agents.md) |
| 5 | オーケストレーションのパターン | [04-orchestration-patterns.md](workshop/lab02-multi-agent/docs/04-orchestration-patterns.md) |
| 6 | ローカルでテストする (マルチエージェント) | [05-test-locally.md](workshop/lab02-multi-agent/docs/05-test-locally.md) |
| 7 | Foundry にデプロイする | [06-deploy-to-foundry.md](workshop/lab02-multi-agent/docs/06-deploy-to-foundry.md) |
| 8 | Playground で確認する | [07-verify-in-playground.md](workshop/lab02-multi-agent/docs/07-verify-in-playground.md) |
| 9 | トラブルシューティング (マルチエージェント) | [08-troubleshooting.md](workshop/lab02-multi-agent/docs/08-troubleshooting.md) |
| 10 | まとめと次のステップ | [09-summary.md](workshop/lab02-multi-agent/docs/09-summary.md) |

---

## メンテナー

<table>
<tr>
    <td align="center"><a href="https://github.com/ShivamGoyal03">
        <img src="https://github.com/ShivamGoyal03.png" width="100px;" alt="Shivam Goyal"/><br />
        <sub><b>Shivam Goyal</b></sub>
    </a><br />
    </td>
</tr>
</table>

---

## 必要なアクセス許可 (クイックリファレンス)

| シナリオ | 必要なロール |
|----------|---------------|
| 新しい Foundry プロジェクトを作成 | **Azure AI Owner** Foundry リソースに対する |
| 既存のプロジェクトにデプロイ (新しいリソース) | **Azure AI Owner** + **Contributor** サブスクリプションに対する |
| 完全に構成済みのプロジェクトにデプロイ | **Reader** アカウントに対する + **Azure AI User** プロジェクトに対する |

> **重要:** Azure `Owner` および `Contributor` ロールに含まれるのは <em>管理</em> 権限のみであり、 <em>開発</em> (データ操作) 権限は含まれません。エージェントの構築とデプロイには **Azure AI User** または **Azure AI Owner** が必要です。

---

## 参考資料

- [クイックスタート: 初めてのホステッド エージェントをデプロイする (VS Code)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent)
- [ホステッド エージェントとは](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [VS Code でホステッド エージェントのワークフローを作成する](https://learn.microsoft.com/azure/foundry/agents/how-to/vs-code-agents-workflow-pro-code)
- [ホステッド エージェントをデプロイする](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Foundry の RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)
- [アーキテクチャ レビュー エージェントのサンプル](https://github.com/Azure-Samples/agent-architecture-review-sample) - MCP ツール、Excalidraw 図、2 種類のデプロイに対応した実践的なホステッド エージェント

---


## ライセンス

[MIT](../../LICENSE)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->