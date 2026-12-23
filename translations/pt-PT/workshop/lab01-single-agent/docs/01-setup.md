# Configuração: extensão, projeto e modelo

⏱️ ~15 min

Neste módulo, instala e verifica a extensão Foundry Toolkit, cria (ou liga-se a) um projeto Foundry e implementa um modelo que o seu agente irá utilizar.

## Passo 1: Instalar o Foundry Toolkit

**Foundry Toolkit para VS Code** é a extensão principal para este workshop. Permite criar projetos, implementar modelos, criar estruturas base de agentes, testar localmente (Agent Inspector)e implementar na cloud, tudo a partir do VS Code.

1. Abra o VS Code e prima `Ctrl+Shift+X` para abrir o painel **Extensões** .
2. Pesquise **Foundry Toolkit**.
3. Instale **Foundry Toolkit para VS Code** (Editor: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Após a instalação, o ícone do **Foundry Toolkit** aparece na Barra de Atividades (barra lateral esquerda).

> *Nota: Em versões mais antigas da extensão, a Barra de Atividades pode apresentar «AI TOOLKIT». A funcionalidade é idêntica.*

![Ícone do Foundry Toolkit selecionado na Barra de Atividades do VS Code, com a barra lateral a apresentar My Resources (projeto com Models, Agents, Tools, Knowledge e Evaluations) e Developer Tools](../../../../../translated_images/pt-PT/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Passo 2: Configurar consoante o seu acesso

> **Escolha o seu percurso:** Expanda a secção abaixo que corresponde à sua configuração. Só precisa de concluir **um** percurso.

<details>
<summary><strong>🅰️ Percurso A - Azure cloud (requer uma subscrição do Azure)</strong></summary>

### Azure CLI

1. Instale a partir de [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifique: `az --version` (espera-se 2.80.0+).
3. Inicie sessão: `az login`

### Opções de autenticação

O [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) utiliza [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) que experimenta vários métodos de autenticação por ordem. Escolha o que se adequa ao seu ambiente:

#### Opção 1: Contas do VS Code (recomendado para workshops)
1. Clique no ícone **Accounts** (contas) (silhueta de uma pessoa) no canto inferior esquerdo do VS Code.
2. Selecione **Sign in to use Microsoft Foundry** (ou **Sign in with Azure**).
3. É aberto um browser; inicie sessão com a conta do Azure que tem acesso à sua subscrição.
4. Regresse ao VS Code. Deverá ver o nome da sua conta no canto inferior esquerdo.

#### Opção 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opção 3: Entidade de serviço (Empresarial/CI)
Para ambientes com acesso restrito ou CI/CD, defina estas variáveis de ambiente no seu `.env` ficheiro:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Como `DefaultAzureCredential` funciona:** Primeiro, tenta utilizar variáveis de ambiente, depois a identidade gerida, em seguida o início de sessão do VS Code e, por último, a Azure CLI; utiliza o primeiro método que tiver êxito. Consulte [a documentação da cadeia de credenciais](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instale: `winget install microsoft.azd` (Windows) ou consulte a [documentação de instalação](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifique: `azd version`
3. Inicie sessão: `azd auth login`

### Docker Desktop (opcional)

O Docker só é necessário se quiser criar contentores localmente. A extensão Foundry trata automaticamente das compilações durante a implementação.

1. Instale a partir de [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifique: `docker info`

### Subscrição do Azure e RBAC

1. Inicie sessão em [portal.azure.com](https://portal.azure.com).
2. Navegue até **Subscriptions** e confirme que pelo menos uma está **Active**.
3. Anote o seu **Subscription ID** — irá precisar dele no Módulo 01.

![Painel Subscriptions do Azure Portal, com uma subscrição ativa e o Subscription ID](../../../../../translated_images/pt-PT/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabela de cenários RBAC

[Hosted Agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) a implementação requer **permissões de ação de dados** que as funções padrão do Azure `Owner` e `Contributor` não **incluem. Utilize a tabela abaixo para determinar de que funções precisa:** :

| Cenário | Funções necessárias | Onde as atribuir |
|----------|---------------|----------------------|
| Criar um novo projeto Foundry | **Azure AI Owner** no recurso Foundry | Recurso Foundry no Azure Portal |
| Implementar num projeto existente (novos recursos) | **Azure AI Owner** + **Contributor** na subscrição | Subscrição + recurso Foundry |
| Implementar num projeto totalmente configurado | **Reader** na conta + **Azure AI User** no projeto | Conta + projeto no Azure Portal |
| Apenas testes locais (sem implementação) | **Azure AI User** no projeto | Projeto no Azure Portal |

> **Ponto-chave:** As funções `Owner` do Azure `Contributor` e *só abrangem permissões de* gestão ((operações ARM).)Precisa de [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ou superior) para *ações de dados* como `agents/write` as necessárias para criar e implementar agentes.

## Ligar-se a um projeto Foundry ou criar um

![Comandos do Foundry Toolkit na Paleta de Comandos do VS Code](../../../../../translated_images/pt-PT/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Prima `Ctrl+Shift+P` → escreva **Foundry Toolkit: Create Project** → selecione-o.
2. Selecione a sua **subscrição do Azure** na lista pendente.
3. Selecione ou crie um **grupo de recursos** (por exemplo, `rg-hosted-agents-workshop`).
4. Selecione uma **região** que suporte agentes alojados: `East US`, `West US 2`, ou `Sweden Central`. Consulte [a disponibilidade por região](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Introduza um nome para o projeto (por exemplo, `workshop-agents`).
6. Aguarde 2–5 minutos pelo aprovisionamento. É apresentada uma notificação de progresso no VS Code.
7. Quando estiver concluído, o projeto aparece na barra lateral do **Foundry Toolkit** em **My Resources**.

![Barra lateral do Foundry Toolkit a apresentar o projeto em My Resources, com os nós Models e Agents](../../../../../translated_images/pt-PT/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Implementar um modelo e atribuir RBAC

O agente alojado precisa de um modelo de IA para gerar respostas.

#### Matriz de seleção de modelos
Consoante as suas necessidades, pode escolher entre diferentes níveis de modelos:

| Modelo | Mais adequado para | Custo | Notas |
|-------|----------|------|-------|
| `gpt-4.1` | Respostas de elevada qualidade e nuances | Mais elevado | Melhores resultados; recomendado para os testes finais |
| `gpt-4.1-mini/gpt-5-mini` | Iteração rápida, custo inferior | Mais baixo | Adequado para desenvolvimento de workshops e testes rápidos |
| `gpt-4.1-nano` | Tarefas simples | O mais baixo | Mais económico, mas com respostas mais simples |

1. Prima `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ou clique em **Model Catalog** na barra lateral, em **Developer Tools** → **Discover**).
2. Pesquise **gpt-4.1** no catálogo.
3. Localize **OpenAI GPT-4.1-mini** (ou `gpt-5-mini` para obter maior qualidade) e clique em **Deploy**.

![Catálogo de modelos que apresenta modelos gpt-4.1 disponíveis para implementação no Microsoft Foundry](../../../../../translated_images/pt-PT/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Na configuração da implementação:
   - **Nome da implementação:** Mantenha o valor predefinido ou introduza um nome personalizado. **Não se esqueça deste nome.**
   - **Destino:** Selecione **Deploy to Foundry Toolkit** → escolha o seu projeto.
5. Clique em **Deploy** e aguarde 1–3 minutos.

> **Recomendação:** Utilize `gpt-4.1-mini/gpt-5-mini` no workshop — é rápido, económico e produz bons resultados.

### Anote os seus valores

Após a implementação, anote estes dois valores (irá precisar deles no Módulo 03):

| Valor | Onde o encontrar |
|-------|-----------------|
| **Ponto final do projeto** | Clique no projeto na barra lateral → a vista de detalhes apresenta o URL (por exemplo, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nome da implementação do modelo** | Expanda o projeto → **Models** → o nome junto ao modelo implementado (por exemplo, `gpt-4.1-mini/gpt-5-mini`) |

### Atribuir a função RBAC

> ⚠️ **Este é o passo que mais frequentemente fica por fazer.** Sem a função correta, a implementação no Módulo 05 irá falhar.

#### De que função preciso?
Consoante o cenário, precisa das seguintes combinações de funções:

| Cenário | Funções necessárias | Onde as atribuir |
|----------|---------------|----------------------|
| Criar um novo projeto Foundry | **Azure AI Owner** no recurso Foundry | Recurso Foundry no Azure Portal |
| Implementar num projeto existente (novos recursos) | **Azure AI Owner** + **Contributor** na subscrição | Subscrição + recurso Foundry |
| Implementar num projeto totalmente configurado | **Reader** na conta + **Azure AI User** no projeto | Conta + projeto no Azure Portal |

**Ponto-chave:** As funções `Owner` do Azure `Contributor` e *só abrangem permissões de gestão. Precisa de* permissões. Precisa de **Azure AI User** (ou superior) para *ações de dados* como as `agents/write` necessárias para criar e implementar agentes.

1. Abra [portal.azure.com](https://portal.azure.com).
2. Pesquise o nome do seu **projeto Foundry** → clique no resultado do tipo **"projeto Foundry Toolkit"** (NÃO na conta principal).
3. Clique em **Access control (IAM)** na navegação à esquerda.
4. Clique em **+ Add** → **Add role assignment**.
5. **separador Role:** Pesquise **Azure AI User**, selecione-o e clique em **Next**.
6. **separador Members:** Selecione **User, group, or service principal** → clique em **+ Select members** → localize e selecione a sua conta → clique em **Select**.
7. Clique em **Review + assign** → **Review + assign** novamente.
8. **Aguarde 1–2 minutos** pela propagação.

> **Porque é necessária esta função??** As funções `Owner`/`Contributor` do Azure **só concedem permissões de gestão. A função** Azure AI User `agents/write` concede a ação de dados necessária para criar e implementar agentes. Consulte [a documentação de RBAC do Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Página Access Control IAM do Azure Portal a apresentar a atribuição da função Azure AI User](../../../../../translated_images/pt-PT/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Percurso B - Local / escalão gratuito (não é necessária uma subscrição do Azure)</strong></summary>

### Foundry Local

O Foundry Local permite-lhe executar modelos de IA no seu próprio computador — não é necessária uma conta na cloud. Pode aceder aos modelos Foundry Local através do Foundry Toolkit, utilizando o catálogo de modelos, da seguinte forma:

1. Aceda à extensão Foundry Toolkit.
2. Na navegação do Foundry Toolkit, aceda a **Developer Tools** > e selecione **Model Catalog**
3. Na nova janela, selecione **local** na barra de navegação. 
4. Desloque-se para baixo até **Phi 4 Mini,** e clique no **botão adicionar** será apresentada uma janela de pop-up a indicar que o modelo está a ser transferido.
5. Quando o modelo tiver sido transferido, pode avançar para o passo seguinte.

</details>

### ✅ Ponto de verificação


- [ ] `Ctrl+Shift+P` → «Foundry Toolkit» apresenta os comandos disponíveis
- [ ] A extensão Foundry Toolkit está instalada e a barra lateral é carregada sem erros
- [ ] O VS Code abre e funciona corretamente
- [ ] `python --version` apresenta 3.12+
- [ ] O ícone do Foundry Toolkit está visível na Barra de Atividades do VS Code
- [ ] **Percurso A:** `az login` tem êxito e a subscrição está Active
- [ ] **Percurso B:** O Foundry Local está em execução (`foundry local status`)
- [ ] **Percurso A:** O projeto Foundry está visível na barra lateral, o modelo está implementado e a função Azure AI User está atribuída
- [ ] **Percurso B:** Foundry Local em execução com um modelo
- [ ] Anotou o seu **ponto final** e o **nome da implementação do modelo**



**Anterior:** [00 - Pré-requisitos](00-prerequisites.md) · **Seguinte:** [02 - Criar um Hosted Agent →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->