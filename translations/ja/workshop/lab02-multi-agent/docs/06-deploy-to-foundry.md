# モジュール 6 - Foundry Agent Service にデプロイする

⏱️ ~10 分

このモジュールでは、ローカルでテストしたマルチエージェント ワークフローを [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) を使用して **ホステッド エージェント**. としてデプロイします。デプロイ プロセスでは Docker コンテナー イメージをビルドし、 [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)にプッシュして、 [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01 との主な違い:** デプロイ プロセスは同じです。Foundry では、マルチエージェント ワークフローは単一のホステッド エージェントとして扱われます。複雑さはコンテナー内にありますが、デプロイの仕組みは同じです `/responses` エンドポイント。

### デプロイ パイプライン

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## 前提条件の確認

デプロイする前に、以下の項目をすべて確認してください。

1. **エージェントがローカルのスモークテストに合格している:**
   - 次の両方のスモークテストを完了していること [モジュール 5](05-test-locally.md) また、ワークフローがギャップ カードと Microsoft Learn URL を含む完全な出力を生成したこと。

2. **次のロールが割り当てられている [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ロール** (デプロイするには、最低でも次のロールが必要です **Foundry Project Manager** プロジェクト スコープで):

   > **注:** Foundry の RBAC ロールは最近名前が変更されました。 **Foundry User**, **Foundry Owner**, および **Foundry Project Manager** は以前、それぞれ Azure AI User、Azure AI Owner、Azure AI Project Manager という名前でした。ロール ID とアクセス許可に変更はありません。

   - 次の場所で確認します [Azure Portal](https://portal.azure.com) → Foundry の <strong>プロジェクト</strong> リソース → **アクセス制御 (IAM)** → <strong>ロールの割り当て</strong> → 次を確認します **Foundry User** (またはそれ以上のロール) が自分のアカウントに割り当てられていること。

3. **VS Code で Azure にサインインしている:**
   - VS Code の左下にあるアカウント アイコンを確認します。アカウント名が表示されているはずです。

4. **`agent.yaml` 値が正しく設定されている:**
   - 次を開いて `PersonalCareerCopilot/agent.yaml` 以下を確認します。
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` は <strong>ここに</strong> 記載されて `AZURE_AI_MODEL_DEPLOYMENT_NAME` いる必要があります。Foundry が実行時に挿入します。宣言する必要があるのは

5. **`requirements.txt` バージョンが正しく設定されている:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## ステップ 1: デプロイを開始する

### オプション A: Agent Inspector からデプロイする (推奨)

F5 でエージェントを実行し、Agent Inspector を開いている場合:

1. Agent Inspector パネルの <strong>右上隅</strong> を確認します。
2. <strong>デプロイ</strong> ボタン (上向き矢印 ↑ が付いたクラウド アイコン) をクリックします。
3. デプロイ ウィザードが開きます。

![Deploy ボタンが表示された Agent Inspector の右上隅 (クラウド アイコン)](../../../../../translated_images/ja/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### オプション B: コマンド パレットからデプロイする

1. `Ctrl+Shift+P` を押して **コマンド パレット** を開きます。
2. 次を入力します: **Foundry Toolkit: Deploy Hosted Agent** を選択します。
3. デプロイ ウィザードが開きます。

---

## ステップ 2: デプロイを構成する

### 2.1 ターゲット プロジェクトを選択する

1. ドロップダウンに Foundry プロジェクトが表示されます。
2. ワークショップ全体で使用したプロジェクトを選択します (例: `workshop-agents`).

### 2.2 コンテナー エージェント ファイルを選択する

1. エージェントのエントリ ポイントを選択するよう求められます。
2. `workshop/lab02-multi-agent/PersonalCareerCopilot/` に移動し、**`main.py`** を選択します。

### 2.3 リソースを構成する

| 設定 | 推奨値 | 備考 |
|---------|------------------|-------|
| <strong>デプロイ方法</strong> | <strong>コンテナー</strong> (推奨) または <strong>コード</strong> | コンテナーでは Docker イメージをビルドし、コードではソースを ZIP としてアップロードします (プレビュー) |
| **コンテナー レジストリ** | **既定の ACR** | Foundry が作成して管理します |
| **CPU** | `0.5` | 既定値。マルチエージェント ワークフローで CPU を増やす必要はありません。モデル呼び出しは I/O バウンド |
| <strong>メモリ</strong> | `1.0Gi` | 既定値。大規模なデータ処理ツールを追加する場合は増やしてください |

---

## ステップ 3: 確認してデプロイする

1. ウィザードにデプロイの概要が表示されます。
2. 内容を確認して、 <strong>確認してデプロイ</strong>.
3. VS Code で進行状況を確認します。

### デプロイ中に行われる処理

VS Code の <strong>出力</strong> パネルを確認します (ドロップダウンで「Microsoft Foundry」を選択):

1. **Docker のビルド** - 次のファイルからコンテナーをビルドします: `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker のプッシュ** - イメージを ACR にプッシュします (初回のデプロイでは 1～3 分かかります).

3. <strong>エージェントの登録</strong> - Foundry が次を使用してホステッド エージェントを作成します: `agent.yaml` メタデータ。エージェント名は `PersonalCareerCopilot`.

4. <strong>コンテナーの起動</strong> - Foundry のマネージド インフラストラクチャで、システム管理 ID を使用してコンテナーを起動します。

> <strong>初回のデプロイには時間がかかる</strong> (Docker がすべてのレイヤーをプッシュするためです)。以降のデプロイではキャッシュされたレイヤーが再利用されるため、より速くなります。

### マルチエージェント固有の注意事項

- **4 つのエージェントすべてが 1 つのコンテナー内にある.** Foundry には単一のホステッド エージェントとして認識されます。WorkflowBuilder グラフは内部で実行されます。
- **MCP 呼び出しは外部に送信される.** コンテナーから次にアクセスするにはインターネット接続が必要です `https://learn.microsoft.com/api/mcp`。Foundry のマネージド インフラストラクチャでは、既定でこれが提供されます。
- **[マネージド ID](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry は **エージェントごとに専用の Entra ID** をデプロイ時に各ホステッド エージェント用に自動作成します。ホステッド環境では、 `DefaultAzureCredential` は自動的にこのエージェント ID に解決されるため、マネージド ID を手動で構成する必要はありません。

---

## ステップ 4: デプロイの状態を確認する

1. **Foundry Toolkit** サイドバーを開きます (アクティビティ バーで Foundry Toolkit アイコンをクリックします).
2. **マイ リソース** の下にある <strong>エージェント</strong> をクリックし、**ホステッド エージェント** タブを選択します。
3. **PersonalCareerCopilot** (または自分のエージェント名) をクリックします。
4. **ホステッド エージェントのプレイグラウンド** が開き、<strong>詳細</strong> タブが表示されます。<strong>デプロイの詳細</strong> → <strong>状態</strong> を確認します:

![詳細タブを開いたホステッド エージェントのプレイグラウンド。デプロイの詳細にエージェントの状態が「実行中」と表示されている](../../../../../translated_images/ja/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| 状態 | 意味 |
|--------|---------|
| <strong>アクティブ</strong> | エージェントは実行中で、要求を受け付ける準備ができています |
| <strong>作成中</strong> | コンテナーを起動しています (30～60 秒待ちます) |
| <strong>失敗</strong> | コンテナーの起動に失敗しました (ログを確認してください。下記を参照) |

> **注:** の <strong>詳細</strong> タブには「Running」や「Started」などのラベルが表示されることがありますが、基盤となる API の状態では `active`/`creating`が使用されます。どちらの表示も同じ状態を示します。

> **マルチエージェントの起動には、単一エージェントより時間がかかります** 。起動時にコンテナーが 4 つのエージェント インスタンスを作成するためです。 `creating` 最大 2 分かかるのは正常です。

---

## よくあるデプロイ エラーと修正方法

### エラー 1: アクセス許可が拒否されました - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**修正方法:** 次のロールを割り当てます: **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ロール (以前の名前は **Azure AI User**) で、割り当て先は <strong>プロジェクト</strong> レベルです。 [モジュール 8 - トラブルシューティング](08-troubleshooting.md) で手順を確認してください。

### エラー 2: Docker が実行されていない

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**修正方法:**
1. Docker Desktop を起動します。
2. 「Docker Desktop is running」と表示されるまで待ちます。
3. 確認方法: `docker info`
4. **Windows:** Docker Desktop の設定で WSL 2 バックエンドが有効になっていることを確認します。
5. 再試行します。

### エラー 3: Docker ビルド中に pip install が失敗する

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**修正方法:** 次を確認します `requirements.txt` と一致していること:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

それでもビルドが失敗する場合は、Docker ネットワークが PyPI をブロックしている可能性があります。次を確認してください `docker info` プロキシの設定を

### エラー 4: ホステッド エージェントで MCP ツールが失敗する

デプロイ後、Gap Analyzer が Microsoft Learn URL を生成しなくなった場合:

**根本原因:** ネットワーク ポリシーによって、コンテナーからの送信 HTTPS がブロックされている可能性があります。

**修正方法:**
1. 通常、Foundry の既定の構成では問題になりません。
2. 発生した場合は、Foundry プロジェクトの仮想ネットワークに送信 HTTPS をブロックする NSG があるか確認します。
3. MCP ツールにはフォールバック URL が組み込まれているため、エージェントは引き続き出力を生成します (ライブ URL がなくても).

---

### チェックポイント

- [ ] デプロイ コマンドが VS Code でエラーなく完了した
- [ ] エージェントが次に表示される **ホステッド エージェント** タブで、 <strong>エージェント</strong> を Foundry Toolkit サイドバーのプロジェクトの下でクリックしたとき
- [ ] エージェント名が `PersonalCareerCopilot` (または自分で選択した名前である)
- [ ] コンテナーの状態が **Started** または **Running**
- [ ] (エラーがある場合) エラーを特定し、修正を適用して、正常に再デプロイした

---

**前へ:** [05 - ローカルでテストする](05-test-locally.md) · **次へ:** [07 - プレイグラウンドで確認する →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->