# セットアップ：拡張機能、プロジェクト、モデル

⏱️ 約15分

このモジュールでは、Foundry Toolkit 拡張機能をインストールして動作を確認し、Foundry プロジェクトを作成 (または接続) して、エージェントが使用するモデルをデプロイします。

## ステップ 1：Foundry Toolkit をインストールする

**VS Code 用 Foundry Toolkit** は、このワークショップの主要な拡張機能です。プロジェクトの作成、モデルのデプロイ、エージェントのひな形作成、ローカルテスト (Agent Inspector)、クラウドへのデプロイをすべて VS Code から実行できます。

1. VS Code を開き、次に `Ctrl+Shift+X` を押して <strong>拡張機能</strong> パネルを開きます。
2. **Foundry Toolkit** を検索します。
3. **VS Code 用 Foundry Toolkit** をインストールします (発行元：Microsoft、ID： `ms-windows-ai-studio.windows-ai-studio`).
4. インストール後、 **Foundry Toolkit** アイコンがアクティビティ バーに表示されます (左サイドバー).

> *注：古いバージョンの拡張機能では、アクティビティ バーに「AI TOOLKIT」と表示されることがあります。機能は同じです.*

![VS Code のアクティビティ バーで Foundry Toolkit アイコンが選択され、サイドバーに My Resources が表示されている画面 (Models、Agents、Tools、Knowledge、Evaluations があるプロジェクト) および Developer Tools](../../../../../translated_images/ja/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## ステップ 2：アクセス権に応じてセットアップする

> **ご自身に合った手順を選択:** 以下から、ご自身のセットアップに合うセクションを展開してください。完了する必要があるのは **1つの** 手順だけです。

<details>
<summary><strong>🅰️ 手順 A - Azure クラウド (Azure サブスクリプションが必要)</strong></summary>

### Azure CLI

1. 次のリンクからインストールします： [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. 確認： `az --version` (2.80.0 以降が必要).
3. サインイン： `az login`

### 認証オプション

[Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) は [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) を使用します。これは複数の認証方法を順番に試します。環境に適した方法を選択してください：

#### オプション 1：VS Code アカウント (ワークショップにおすすめ)
1. VS Code の左下にある <strong>アカウント</strong> アイコン (人物のシルエット) をクリックします。
2. **Microsoft Foundry を使用するためにサインイン** (または **Azure でサインイン**) を選択します。
3. ブラウザーが開きます。サブスクリプションへのアクセス権がある Azure アカウントでサインインします。
4. VS Code に戻ります。左下にアカウント名が表示されます。

#### オプション 2：Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### オプション 3：サービス プリンシパル (エンタープライズ/CI)
制限された環境や CI/CD パイプラインの場合は、以下の環境変数を `.env` ファイルに設定します：
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **仕組み `DefaultAzureCredential` の動作:** まず環境変数、次にマネージド ID、続いて VS Code サインイン、最後に Azure CLI を試し、最初に成功した方法を使用します。詳しくは [資格情報チェーンのドキュメント](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. インストール： `winget install microsoft.azd` (Windows) または次を参照してください： [インストールのドキュメント](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. 確認： `azd version`
3. サインイン： `azd auth login`

### Docker Desktop (任意)

Docker が必要なのは、コンテナーをローカルでビルドする場合だけです。Foundry 拡張機能はデプロイ時にビルドを自動的に処理します。

1. 次のリンクからインストールします： [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. 確認： `docker info`

### Azure サブスクリプションと RBAC

1. 次にサインインします： [portal.azure.com](https://portal.azure.com).
2. 次に移動します： <strong>サブスクリプション</strong> 少なくとも 1 つが <strong>アクティブ</strong>.
3. であることを確認します **サブスクリプション ID** を控えてください。モジュール 01 で必要になります。

![アクティブなサブスクリプションとサブスクリプション ID が表示された Azure Portal の「サブスクリプション」ブレード](../../../../../translated_images/ja/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC シナリオ表

[ホステッド エージェントの](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) デプロイには、標準の Azure ロールに含まれない **データ アクション** 権限が必要です。下の表を使って、必要なロールを確認してください： `Owner` および `Contributor` ロールには <strong>含まれていません</strong> 必要なロールを確認してください：

| シナリオ | 必要なロール | 割り当て先 |
|----------|---------------|----------------------|
| 新しい Foundry プロジェクトを作成 | **Azure AI Owner** Foundry リソースに割り当て | Azure Portal の Foundry リソース |
| 既存のプロジェクトにデプロイ (新しいリソース) | **Azure AI Owner** + **Contributor** サブスクリプションに割り当て | サブスクリプション + Foundry リソース |
| 完全に構成済みのプロジェクトにデプロイ | **Reader** アカウントに割り当て + **Azure AI User** プロジェクトに割り当て | Azure Portal のアカウント + プロジェクト |
| ローカルテストのみ (デプロイなし) | **Azure AI User** プロジェクトに割り当て | Azure Portal のプロジェクト |

> **重要なポイント:** Azure `Owner` および `Contributor` ロールでカバーされるのは <em>管理</em> 権限 (ARM 操作)だけです。必要なのは [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (以上のロール) であり、 *データ アクション* （例： `agents/write` エージェントの作成とデプロイに必要な操作）を実行するためです。

## Foundry プロジェクトに接続または作成する

![VS Code のコマンド パレットにある Foundry Toolkit コマンド](../../../../../translated_images/ja/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. `Ctrl+Shift+P` を押します → **Foundry Toolkit: Create Project** と入力します → それを選択します。
2. ドロップダウンから **Azure サブスクリプション** を選択します。
3. **リソース グループ** を選択または作成します (例： `rg-hosted-agents-workshop`).
4. ホステッド エージェントに対応している <strong>リージョン</strong> を選択します： `East US`, `West US 2`、または `Sweden Central`。詳しくは [リージョンの提供状況](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) をご覧ください。
5. プロジェクト名を入力します (例： `workshop-agents`).
6. プロビジョニングに 2～5 分かかります。進行状況の通知が VS Code に表示されます。
7. 完了すると、プロジェクトが **Foundry Toolkit** サイドバーの **My Resources**.

![Foundry Toolkit サイドバーに、My Resources の下にプロジェクトとその Models および Agents ノードが表示されている画面](../../../../../translated_images/ja/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## モデルをデプロイして RBAC を割り当てる

ホステッド エージェントが応答を生成するには、AI モデルが必要です。

#### モデル選択マトリックス
ニーズに応じて、さまざまなモデルの階層から選択できます：

| モデル | 最適な用途 | コスト | 備考 |
|-------|----------|------|-------|
| `gpt-4.1` | 高品質でニュアンスのある応答 | 高い | 最高の結果。最終テストにおすすめ |
| `gpt-4.1-mini/gpt-5-mini` | 高速な反復、低コスト | 低い | ワークショップでの開発や迅速なテストに適している |
| `gpt-4.1-nano` | 軽量なタスク | 最低 | 最もコスト効率が高いが、応答は比較的シンプル |

1. `Ctrl+Shift+P` を押します → **Foundry Toolkit: Open Model Catalog** を選択します (または、サイドバーの **Developer Tools** → **Discover** の下にある **Model Catalog** をクリックします)。
2. カタログ内で **gpt-4.1** を検索します。
3. **OpenAI GPT-4.1-mini** (または、より高品質なモデルである `gpt-5-mini`) を見つけて、<strong>デプロイ</strong> をクリックします。

![Microsoft Foundry へのデプロイに利用できる gpt-4.1 モデルが表示された Model Catalog](../../../../../translated_images/ja/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. デプロイ構成で：
   - **デプロイ名:** 既定の名前のままにするか、任意の名前を入力します。 **この名前を控えてください.**
   - **ターゲット:** を選択します **Foundry Toolkit にデプロイ** → プロジェクトを選択します。
5. <strong>デプロイ</strong> をクリックし、1～3 分待ちます。

> **おすすめ:** を使用してください `gpt-4.1-mini/gpt-5-mini` ワークショップには、速度と手頃な価格を兼ね備え、良好な結果が得られます。

### 値を控える

デプロイ後、次の 2 つの値を控えてください (モジュール 03 で必要になります):

| 値 | 確認場所 |
|-------|-----------------|
| **プロジェクト エンドポイント** | サイドバーでプロジェクトをクリック → 詳細ビューに URL が表示されます (例： `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| <strong>モデルのデプロイ名</strong> | プロジェクトを展開 → **Models** → デプロイしたモデルの横にある名前 (例： `gpt-4.1-mini/gpt-5-mini`) |

### RBAC ロールを割り当てる

> ⚠️ **最も見落とされやすい手順です.** 正しいロールがないと、モジュール 05 のデプロイは失敗します。

#### どのロールが必要ですか？
シナリオに応じて、次のロールの組み合わせが必要です：

| シナリオ | 必要なロール | 割り当て先 |
|----------|---------------|----------------------|
| 新しい Foundry プロジェクトを作成 | **Azure AI Owner** Foundry リソースに割り当て | Azure Portal の Foundry リソース |
| 既存のプロジェクトにデプロイ (新しいリソース) | **Azure AI Owner** + **Contributor** サブスクリプションに割り当て | サブスクリプション + Foundry リソース |
| 完全に構成済みのプロジェクトにデプロイ | **Reader** アカウントに割り当て + **Azure AI User** プロジェクトに割り当て | Azure Portal のアカウント + プロジェクト |

**重要なポイント:** Azure `Owner` および `Contributor` ロールでカバーされるのは <em>管理</em> 権限だけです。必要なのは **Azure AI User** (以上のロール) であり、 *データ アクション* （例： `agents/write` エージェントの作成とデプロイに必要な操作）を実行するためです。

1. 開きます [portal.azure.com](https://portal.azure.com).
2. ご自身の **Foundry プロジェクト** 名を検索し、結果の種類が **"Foundry Toolkit project"** (である項目をクリックします。親アカウントではありません).
3. 左側のナビゲーションで **アクセス制御 (IAM)** をクリックします。
4. **+ 追加** → <strong>ロールの割り当てを追加</strong> をクリックします。
5. **「ロール」タブ:** を検索します **Azure AI User**, を選択して、 <strong>次へ</strong>.
6. **「メンバー」タブ:** を選択します **ユーザー、グループ、またはサービス プリンシパル** → をクリックします **+ メンバーを選択** → 自分を見つけて選択 → をクリックします <strong>選択</strong>.
7. <strong>確認と割り当て</strong> → <strong>確認と割り当て</strong> の順にクリックします。
8. **1～2 分待ちます** 反映されるまで。

> **このロールが必要な理由?** Azure `Owner`/`Contributor` では管理権限のみが付与されます。 **Azure AI User** ロールでは、エージェントの作成とデプロイに必要な `agents/write` データ アクションが許可されます。詳しくは [Foundry RBAC のドキュメント](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User ロールの割り当てが表示された Azure Portal のアクセス制御 IAM ページ](../../../../../translated_images/ja/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ 手順 B - ローカル / 無料枠 (Azure サブスクリプションは不要)</strong></summary>

### Foundry Local

Foundry Local を使うと、自分のマシン上で AI モデルを実行できます。クラウド アカウントは不要です。次の手順で、モデル カタログを通じて Foundry Toolkit から Foundry Local モデルにアクセスできます：

1. Foundry Toolkit 拡張機能に移動します。
2. Foundry Toolkit のナビゲーションで **Developer Tools** > に移動し、 **Model Catalog**
3. 新しいウィンドウで、 **local** をナビゲーション バーから選択します。 
4. 下にスクロールして **Phi 4 Mini,** を見つけ、 <strong>追加ボタン</strong> をクリックすると、モデルのダウンロード中であることを示すポップアップが表示されます。
5. モデルのダウンロードが完了したら、次の手順に進めます。

</details>

### ✅ チェックポイント


- [ ] `Ctrl+Shift+P` → 「Foundry Toolkit」に利用可能なコマンドが表示される
- [ ] Foundry Toolkit 拡張機能がインストールされ、エラーなしでサイドバーが読み込まれる
- [ ] VS Code が正常に起動して動作する
- [ ] `python --version` 3.12 以降と表示される
- [ ] VS Code のアクティビティ バーに Foundry Toolkit アイコンが表示される
- [ ] **手順 A:** `az login` が成功し、サブスクリプションがアクティブである
- [ ] **手順 B:** Foundry Local が実行中である (`foundry local status`)
- [ ] **手順 A:** Foundry プロジェクトがサイドバーに表示され、モデルがデプロイされ、Azure AI User ロールが割り当てられている
- [ ] **手順 B:** Foundry Local がモデルとともに実行中である
- [ ] 次の値を控えました： <strong>エンドポイント</strong> および <strong>モデルのデプロイ名</strong>



**前へ:** [00 - 前提条件](00-prerequisites.md) · **次へ:** [02 - ホステッド エージェントを作成 →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**免責事項**：
本書類は AI 翻訳サービス [Co-op Translator](https://github.com/Azure/co-op-translator) を使用して翻訳されています。正確性を期していますが、自動翻訳には誤りや不正確な部分が含まれる可能性があることをご承知おきください。原文の原語版が正式な情報源とみなされるべきです。重要な情報については、専門の人間による翻訳を推奨します。本翻訳の利用により生じたいかなる誤解や解釈違いについても、当方は責任を負いかねます。
<!-- CO-OP TRANSLATOR DISCLAIMER END -->