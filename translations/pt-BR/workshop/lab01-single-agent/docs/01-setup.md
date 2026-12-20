# Configuração: extensão, projeto e modelo

⏱️ ~15 min

Neste módulo, você instala e verifica a extensão Foundry Toolkit, cria (ou se conecta a) um projeto Foundry e implanta um modelo que seu agente usará.

## Etapa 1: instalar o Foundry Toolkit

**Foundry Toolkit for VS Code** é a extensão principal deste workshop. Ela oferece criação de projetos, implantação de modelos, estruturação de agentes, testes locais (Agent Inspector)e implantação na nuvem — tudo no VS Code.

1. Abra o VS Code e pressione `Ctrl+Shift+X` para abrir o painel de **Extensões** .
2. Pesquise por **Foundry Toolkit**.
3. Instale **Foundry Toolkit for VS Code** (Publicador: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Após a instalação, o ícone do **Foundry Toolkit** aparece na Barra de Atividades (barra lateral esquerda).

> *Observação: em versões mais antigas da extensão, a Barra de Atividades pode exibir “AI TOOLKIT”. A funcionalidade é idêntica.*

![Ícone do Foundry Toolkit selecionado na Barra de Atividades do VS Code, com a barra lateral exibindo Meus recursos (projeto com Modelos, Agentes, Ferramentas, Conhecimento e Avaliações) e Ferramentas do desenvolvedor](../../../../../translated_images/pt-BR/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Etapa 2: configure conforme seu acesso

> **Escolha seu caminho:** Expanda a seção abaixo que corresponde à sua configuração. Você só precisa concluir **um** caminho.

<details>
<summary><strong>🅰️ Caminho A — Azure na nuvem (requer uma assinatura do Azure)</strong></summary>

### CLI do Azure

1. Instale em [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Verifique: `az --version` (espera-se a versão 2.80.0 ou superior).
3. Entre: `az login`

### Opções de autenticação

O [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) usa [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) que tenta vários métodos de autenticação em sequência. Escolha o que melhor se adapta ao seu ambiente:

#### Opção 1: contas do VS Code (recomendado para workshops)
1. Clique no ícone de **Contas** ícone (silhueta de pessoa) no canto inferior esquerdo do VS Code.
2. Selecione **Entre para usar o Microsoft Foundry** (ou **Entre com o Azure**).
3. Um navegador será aberto. Entre com a conta do Azure que tem acesso à sua assinatura.
4. Volte ao VS Code. O nome da sua conta deverá aparecer no canto inferior esquerdo.

#### Opção 2: CLI do Azure
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opção 3: entidade de serviço (Empresarial/CI)
Para ambientes restritos ou pipelines de CI/CD, defina estas variáveis de ambiente no seu `.env` arquivo:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Como `DefaultAzureCredential` funciona:** Primeiro, tenta usar variáveis de ambiente; depois, identidade gerenciada; em seguida, a entrada do VS Code; e, por fim, a CLI do Azure — e usa a primeira opção que funcionar. Consulte [a documentação da cadeia de credenciais](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Instale: `winget install microsoft.azd` (Windows) ou consulte [a documentação de instalação](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Verifique: `azd version`
3. Entre: `azd auth login`

### Docker Desktop (opcional)

O Docker só é necessário se você quiser criar contêineres localmente. A extensão Foundry realiza as compilações automaticamente durante a implantação.

1. Instale em [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Verifique: `docker info`

### Assinatura do Azure e RBAC

1. Entre em [portal.azure.com](https://portal.azure.com).
2. Acesse **Assinaturas** e confirme se pelo menos uma está **Ativa**.
3. Anote o **ID da assinatura** — você precisará dele no Módulo 01.

![Painel Assinaturas do Portal do Azure exibindo uma assinatura ativa com o ID da assinatura](../../../../../translated_images/pt-BR/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabela de cenários de RBAC

[Agente hospedado](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) a implantação requer **permissões de ação de dados** que as funções padrão do Azure `Owner` e `Contributor` não **incluem. Use a tabela abaixo para determinar de quais funções você precisa:** Funções necessárias

| Cenário | Funções necessárias | Onde atribuí-las |
|----------|---------------|----------------------|
| Criar um novo projeto Foundry | **Azure AI Owner** no recurso Foundry | Recurso Foundry no Portal do Azure |
| Implantar em um projeto existente (novos recursos) | **Azure AI Owner** + **Contributor** na assinatura | Assinatura + recurso Foundry |
| Implantar em um projeto totalmente configurado | **Reader** na conta + **Azure AI User** no projeto | Conta + projeto no Portal do Azure |
| Somente testes locais (sem implantação) | **Azure AI User** no projeto | Projeto no Portal do Azure |

> **Ponto principal:** Azure `Owner` e `Contributor` as funções cobrem apenas *gerenciamento* permissões (operações ARM). Você precisa de [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ou superior) para *ações de dados* como `agents/write` que é necessária para criar e implantar agentes.

## Conecte-se a um projeto Foundry ou crie um

![Comandos do Foundry Toolkit na Paleta de Comandos do VS Code](../../../../../translated_images/pt-BR/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Pressione `Ctrl+Shift+P` → digite **Foundry Toolkit: Create Project** → selecione-o.
2. Selecione sua **assinatura do Azure** no menu suspenso.
3. Selecione ou crie um **grupo de recursos** (por exemplo, `rg-hosted-agents-workshop`).
4. Selecione uma **região** compatível com agentes hospedados: `East US`, `West US 2`, ou `Sweden Central`. Consulte [a disponibilidade por região](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Insira um nome para o projeto (por exemplo, `workshop-agents`).
6. Aguarde de 2 a 5 minutos para o provisionamento. Uma notificação de progresso aparecerá no VS Code.
7. Quando o processo for concluído, seu projeto aparecerá na barra lateral do **Foundry Toolkit** em **Meus recursos**.

![Barra lateral do Foundry Toolkit exibindo o projeto em Meus recursos, com os nós Modelos e Agentes](../../../../../translated_images/pt-BR/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Implante um modelo e atribua o RBAC

Seu agente hospedado precisa de um modelo de IA para gerar respostas.

#### Matriz de seleção de modelos
Conforme suas necessidades, você pode escolher entre diferentes níveis de modelo:

| Modelo | Ideal para | Custo | Observações |
|-------|----------|------|-------|
| `gpt-4.1` | Respostas de alta qualidade e nuances | Mais alto | Melhores resultados; recomendado para os testes finais |
| `gpt-4.1-mini/gpt-5-mini` | Iteração rápida e menor custo | Mais baixo | Ideal para o desenvolvimento do workshop e testes rápidos |
| `gpt-4.1-nano` | Tarefas leves | O mais baixo | Mais econômico, mas com respostas mais simples |

1. Pressione `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ou clique em **Model Catalog** na barra lateral, em **Developer Tools** → **Discover**).
2. Pesquise por **gpt-4.1** no catálogo.
3. Encontre **OpenAI GPT-4.1-mini** (ou `gpt-5-mini` para obter melhor qualidade) e clique em **Deploy**.

![Catálogo de modelos exibindo modelos gpt-4.1 disponíveis para implantação no Microsoft Foundry](../../../../../translated_images/pt-BR/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Na configuração da implantação:
   - **Nome da implantação:** Mantenha o padrão ou insira um nome personalizado. **Lembre-se deste nome.**
   - **Destino:** Selecione **Deploy to Foundry Toolkit** → escolha seu projeto.
5. Clique em **Deploy** e aguarde de 1 a 3 minutos.

> **Recomendação:** Use `gpt-4.1-mini/gpt-5-mini` no workshop: é rápido, acessível e produz bons resultados.

### Anote seus valores

Após a implantação, anote estes dois valores (você precisará deles no Módulo 03):

| Valor | Onde encontrar |
|-------|-----------------|
| **Endpoint do projeto** | Clique no projeto na barra lateral → a visualização de detalhes mostra a URL (por exemplo, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nome da implantação do modelo** | Expanda o projeto → **Models** → o nome ao lado do modelo implantado (por exemplo, `gpt-4.1-mini/gpt-5-mini`) |

### Atribua a função RBAC

> ⚠️ **Esta é a etapa mais comumente esquecida.** Sem a função correta, a implantação no Módulo 05 falhará.

#### De qual função preciso?
Dependendo do seu cenário, você precisa das seguintes combinações de funções:

| Cenário | Funções necessárias | Onde atribuí-las |
|----------|---------------|----------------------|
| Criar um novo projeto Foundry | **Azure AI Owner** no recurso Foundry | Recurso Foundry no Portal do Azure |
| Implantar em um projeto existente (novos recursos) | **Azure AI Owner** + **Contributor** na assinatura | Assinatura + recurso Foundry |
| Implantar em um projeto totalmente configurado | **Reader** na conta + **Azure AI User** no projeto | Conta + projeto no Portal do Azure |

**Ponto principal:** Azure `Owner` e `Contributor` as funções cobrem apenas *gerenciamento* permissões. Você precisa de **Azure AI User** (ou superior) para *ações de dados* como `agents/write` necessárias para criar e implantar agentes.

1. Abra [portal.azure.com](https://portal.azure.com).
2. Pesquise pelo nome do seu **projeto Foundry** → clique no resultado do tipo **"projeto Foundry Toolkit"** (NÃO a conta pai).
3. Clique em **Controle de acesso (IAM)** na navegação à esquerda.
4. Clique em **+ Adicionar** → **Adicionar atribuição de função**.
5. **guia Função:** Pesquise por **Azure AI User**, selecione-a e clique em **Avançar**.
6. **guia Membros:** Selecione **Usuário, grupo ou entidade de serviço** → clique em **+ Selecionar membros** → encontre e selecione você mesmo → clique em **Selecionar**.
7. Clique em **Examinar + atribuir** → **Examinar + atribuir** novamente.
8. **Aguarde de 1 a 2 minutos** para a propagação.

> **Por que essa função??** Azure `Owner`/`Contributor` concede apenas permissões de gerenciamento. A função **Azure AI User** concede a `agents/write` ação de dados necessária para criar e implantar agentes. Consulte [a documentação de RBAC do Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Página Controle de acesso (IAM) do Portal do Azure exibindo a atribuição da função Azure AI User](../../../../../translated_images/pt-BR/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Caminho B — local / nível gratuito (não é necessária uma assinatura do Azure)</strong></summary>

### Foundry Local

O Foundry Local permite executar modelos de IA na sua própria máquina — sem precisar de uma conta na nuvem. Você pode acessar modelos do Foundry Local usando o Foundry Toolkit pelo catálogo de modelos, conforme indicado a seguir:

1. Acesse a extensão Foundry Toolkit.
2. Na navegação do Foundry Toolkit, acesse **Developer Tools** > e selecione **Model Catalog**
3. Na nova janela, selecione **local** na barra de navegação. 
4. Role a tela para baixo até **Phi 4 Mini,** e clique no **botão adicionar** uma janela pop-up aparecerá indicando que o modelo está sendo baixado.
5. Depois que o modelo for baixado, você poderá prosseguir para a próxima etapa.

</details>

### ✅ Ponto de verificação


- [ ] `Ctrl+Shift+P` → “Foundry Toolkit” exibe os comandos disponíveis
- [ ] A extensão Foundry Toolkit está instalada e a barra lateral é carregada sem erros
- [ ] O VS Code abre e funciona corretamente
- [ ] `python --version` exibe a versão 3.12 ou superior
- [ ] Ícone do Foundry Toolkit visível na Barra de Atividades do VS Code
- [ ] **Caminho A:** `az login` funciona, a assinatura está Ativa
- [ ] **Caminho B:** Foundry Local está em execução (`foundry local status`)
- [ ] **Caminho A:** Projeto Foundry visível na barra lateral, modelo implantado, função Azure AI User atribuída
- [ ] **Caminho B:** Foundry Local em execução com um modelo
- [ ] Você anotou seu **endpoint** e o **nome da implantação do modelo**



**Anterior:** [00 - Pré-requisitos](00-prerequisites.md) · **Próximo:** [02 - Criar agente hospedado →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->