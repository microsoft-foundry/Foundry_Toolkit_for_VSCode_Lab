# Módulo 6 - Implantar no Foundry Agent Service

⏱️ ~10 min

Neste módulo, você implanta seu fluxo de trabalho multiagente testado localmente no [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) como um **Hosted Agent**. O processo de implantação cria uma imagem de contêiner do Docker, envia-a para o [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)e cria uma versão de agente hospedado no [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Principal diferença em relação ao Lab 01:** O processo de implantação é idêntico. O Foundry trata seu fluxo de trabalho multiagente como um único agente hospedado: a complexidade fica dentro do contêiner, mas a superfície de implantação é a mesma `/responses` endpoint.

### Pipeline de implantação

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Verificação dos pré-requisitos

Antes de implantar, verifique todos os itens abaixo:

1. **O agente é aprovado nos testes de fumaça locais:**
   - Você concluiu os dois testes de fumaça do [Módulo 5](05-test-locally.md) e o fluxo de trabalho gerou uma saída completa com cartões de lacunas e URLs do Microsoft Learn.

2. **Você tem a função [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) para implantar, você precisa, no mínimo, da função** (Foundry Project Manager **no escopo do projeto** Observação):

   > **As funções RBAC do Foundry foram renomeadas recentemente::** Foundry User **Foundry Owner**, **e**, Foundry Project Manager **anteriormente eram chamadas Azure AI User, Azure AI Owner e Azure AI Project Manager. Os IDs das funções e as permissões não foram alterados.** Verifique no

   - Azure Portal [→ seu recurso de](https://portal.azure.com) projeto **Foundry →** Controle de acesso **IAM (Atribuições de função)** → **→ confirme se** Foundry User **ou uma função superior** (está listado para sua conta.) Você está conectado ao Azure no VS Code

3. **Verifique o ícone Contas no canto inferior esquerdo do VS Code. O nome da sua conta deve estar visível.:**
   - tem os valores corretos

4. **`agent.yaml` Abra:**
   - e verifique: `PersonalCareerCopilot/agent.yaml` é
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` não **listado aqui: o Foundry o injeta em tempo de execução. Somente** precisa ser declarado. `AZURE_AI_MODEL_DEPLOYMENT_NAME` tem as versões corretas

5. **`requirements.txt` Etapa 1: Iniciar a implantação:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Opção A: Implantar pelo Agent Inspector

### recomendado (Se o agente estiver em execução via F5 com o Agent Inspector aberto:)

Observe o

1. canto superior direito **do painel Agent Inspector.** Clique no botão
2. Deploy **ícone de nuvem com uma seta para cima ↑** O assistente de implantação será aberto. (Canto superior direito do Agent Inspector exibindo o botão Deploy).
3. ícone de nuvem

![Opção B: Implantar pela Paleta de Comandos (Pressione)](../../../../../translated_images/pt-BR/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### para abrir a

1. Paleta de Comandos `Ctrl+Shift+P` Digite: **Foundry Toolkit: Deploy Hosted Agent**.
2. e selecione essa opção. **O assistente de implantação será aberto.** Etapa 2: Configurar a implantação
3. 2.1 Selecionar o projeto de destino

---

## Um menu suspenso exibe seus projetos do Foundry.

### Selecione o projeto que você usou durante todo o workshop

1. por exemplo,
2. 2.2 Selecionar o arquivo do agente de contêiner (Você deverá selecionar o ponto de entrada do agente. `workshop-agents`).

### Navegue até

1. e escolha
2. 2.3 Configurar os recursos `workshop/lab02-multi-agent/PersonalCareerCopilot/` Configuração **`main.py`**.

### Valor recomendado

| Observações | Método de implantação | Contêiner |
|---------|------------------|-------|
| **recomendado** | **ou** (Código) O Contêiner cria uma imagem do Docker; Código carrega o código-fonte como um ZIP **prévia** | Registro de contêineres (ACR padrão) |
| **O Foundry cria e gerencia um para você** | **CPU** | Padrão. Fluxos de trabalho multiagente não precisam de mais CPU porque as chamadas de modelo são limitadas por E/S |
| **limitadas por E/S** | `0.5` | Memória/Padrão. Aumente se você adicionar ferramentas de processamento de grandes volumes de dados |
| **Etapa 3: Confirmar e implantar** | `1.0Gi` | O assistente exibe um resumo da implantação. |

---

## Revise e clique em

1. Confirm and Deploy
2. Acompanhe o progresso no VS Code. **O que acontece durante a implantação**.
3. Observe o painel

### Output

do VS Code **selecione o menu suspenso "Microsoft Foundry"** Build do Docker (- Cria o contêiner com base no seu):

1. **Envio do Docker** - Envia a imagem para o ACR `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **1 a 3 minutos na primeira implantação** Registro do agente (- O Foundry cria um agente hospedado usando os).

3. **metadados. O nome do agente é** Inicialização do contêiner `agent.yaml` - O contêiner é iniciado na infraestrutura gerenciada do Foundry com uma identidade gerenciada pelo sistema. `PersonalCareerCopilot`.

4. **A primeira implantação é mais demorada** O Docker envia todas as camadas

> **. As implantações seguintes reutilizam as camadas em cache e são mais rápidas.** (Observações específicas sobre agentes multiagente)Os quatro agentes estão dentro de um único contêiner

### O Foundry identifica um único agente hospedado. O grafo do WorkflowBuilder é executado internamente.

- **As chamadas MCP são feitas para fora.** O contêiner precisa de acesso à Internet para acessar
- **. Por padrão, a infraestrutura gerenciada do Foundry fornece esse acesso..** Identidade gerenciada `https://learn.microsoft.com/api/mcp`O Foundry cria automaticamente uma
- **[identidade Entra dedicada para cada agente](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** para cada Hosted Agent no momento da implantação. No ambiente hospedado, **é resolvido automaticamente para essa identidade do agente: não é necessária nenhuma configuração manual de identidade gerenciada.** Etapa 4: Verificar o status da implantação `DefaultAzureCredential` Abra a barra lateral do

---

## Foundry Toolkit

1. clique no ícone do Foundry Toolkit na Barra de Atividades **Em seu projeto, na seção** My Resources (clique em).
2. Agents **e selecione a guia**, Hosted Agent **Clique em**, PersonalCareerCopilot **ou no nome do seu agente** O playground do
3. Hosted Agent **é aberto na guia** (Details).
4. . Verifique **Deployment Details** Status **Playground do agente hospedado aberto na guia Details, com Deployment Details mostrando o status do agente como Running** Status **Significado** → **ativo**:

![O agente está em execução e pronto para aceitar solicitações](../../../../../translated_images/pt-BR/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| criando | O contêiner está iniciando |
|--------|---------|
| **aguarde de 30 a 60 segundos** | falhou |
| **Falha ao iniciar o contêiner** | verifique os logs; veja abaixo (Observação) |
| **A guia** | Details (pode exibir rótulos como "Running" ou "Started", enquanto o status da API subjacente usa) |

> **. Ambas as exibições indicam o mesmo estado.:** A inicialização multiagente demora mais **do que a de um agente único, pois o contêiner cria quatro instâncias de agente na inicialização.** por até 2 minutos é normal. `active`/`creating`Erros comuns de implantação e soluções

> **Erro 1: Permissão negada -** Solução `creating` Atribua a função

---

## Foundry User

### anteriormente `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Azure AI User:** no nível do **[projeto](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** . Consulte (Módulo 8 - Solução de problemas **para ver instruções passo a passo.**) Erro 2: O Docker não está em execução **Solução** Inicie o Docker Desktop. [Aguarde até que apareça "Docker Desktop is running".](08-troubleshooting.md) Verifique:

### Windows

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Certifique-se de que o backend WSL 2 esteja habilitado nas configurações do Docker Desktop.:**
1. Tente novamente.
2. Erro 3: falha no pip install durante a criação do Docker
3. Solução `docker info`
4. **Verifique se:** corresponde a:
5. Se o build ainda falhar, sua rede Docker pode estar bloqueando o PyPI. Verifique

### as configurações de proxy.

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Erro 4: a ferramenta MCP falha no agente hospedado:** Se o Gap Analyzer parar de produzir URLs do Microsoft Learn após a implantação: `requirements.txt` Causa raiz
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

A política de rede pode estar bloqueando o HTTPS de saída do contêiner. `docker info` Solução

### Isso geralmente não é um problema com a configuração padrão do Foundry.

Se isso ocorrer, verifique se a rede virtual do projeto do Foundry tem um NSG bloqueando o HTTPS de saída.

**A ferramenta MCP tem URLs alternativas integradas, então o agente ainda produzirá uma saída:** sem URLs ativas

**Ponto de verificação:**
1. O comando de implantação foi concluído sem erros no VS Code
2. O agente aparece na guia
3. Hosted Agent (quando você clica em).

---

### Agents

- [ ] no seu projeto, na barra lateral do Foundry Toolkit
- [ ] O nome do agente é **ou o nome escolhido por você** O status do contêiner mostra **Started** ou
- [ ] Running `PersonalCareerCopilot` (Se houver erros)
- [ ] Você identificou o erro, aplicou a correção e implantou novamente com sucesso **Anterior** 05 - Testar localmente **Próximo**
- [ ] (07 - Verificar no Playground →) Anterior

---

**05 - Testar localmente:** [Próximo](05-test-locally.md) · **07 - Verificar no Playground →:** [07 - Verificar no Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->