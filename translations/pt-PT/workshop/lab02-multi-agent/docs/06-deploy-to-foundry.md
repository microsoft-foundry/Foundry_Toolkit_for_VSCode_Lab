# Módulo 6 - Implementar no Foundry Agent Service

⏱️ ~10 min

Neste módulo, implementa o fluxo de trabalho multiagente testado localmente no [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) como um **agente alojado**. O processo de implementação cria uma imagem de contentor Docker, envia-a para o [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)e cria uma versão de agente alojado no [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Principal diferença em relação ao Laboratório 01:** O processo de implementação é idêntico. O Foundry trata o fluxo de trabalho multiagente como um único agente alojado: a complexidade está dentro do contentor, mas a superfície de implementação é a mesma `/responses` ponto final.

### Pipeline de implementação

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

Antes de implementar, confirme cada um dos itens abaixo:

1. **O agente passa nos testes locais básicos:**
   - Concluiu ambos os testes básicos no [Módulo 5](05-test-locally.md) e o fluxo de trabalho produziu resultados completos com cartões de lacunas e URLs do Microsoft Learn.

2. **Tem a função [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ;** (para implementar, precisa, no mínimo, da função **Foundry Project Manager** ao nível do projeto):

   > **Nota:** As funções RBAC do Foundry foram recentemente renomeadas: **Foundry User**, **Foundry Owner**, e **Foundry Project Manager** eram anteriormente denominadas Azure AI User, Azure AI Owner e Azure AI Project Manager. Os IDs das funções e as permissões não foram alterados.

   - Verifique no [Azure Portal](https://portal.azure.com) → o recurso do seu projeto do **projeto** → **Controlo de acesso (IAM)** → **Atribuições de funções** → confirme que a função **Foundry User** (ou superior) está atribuída à sua conta.

3. **Tem sessão iniciada no Azure no VS Code:**
   - Verifique o ícone Contas no canto inferior esquerdo do VS Code. O nome da sua conta deverá estar visível.

4. **`agent.yaml` tem os valores corretos:**
   - Abra `PersonalCareerCopilot/agent.yaml` e verifique:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` é **não** está listado aqui: o Foundry injeta-o durante a execução. Só `AZURE_AI_MODEL_DEPLOYMENT_NAME` tem de ser declarado.

5. **`requirements.txt` tem as versões corretas:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Passo 1: Iniciar a implementação

### Opção A: Implementar a partir do Agent Inspector (recomendado)

Se o agente estiver em execução com F5 e o Agent Inspector estiver aberto:

1. Observe o **canto superior direito** do painel Agent Inspector.
2. Clique no botão **Implementar** (ícone de nuvem com uma seta para cima ↑) (ícone de nuvem com uma seta para cima ↑).
3. O assistente de implementação é aberto.

![Canto superior direito do Agent Inspector, mostrando o botão Implementar (ícone de nuvem)](../../../../../translated_images/pt-PT/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Opção B: Implementar a partir da Paleta de Comandos

1. Prima `Ctrl+Shift+P` para abrir a **Paleta de Comandos**.
2. Escreva: **Foundry Toolkit: Deploy Hosted Agent** e selecione-o.
3. O assistente de implementação é aberto.

---

## Passo 2: Configurar a implementação

### 2.1 Selecionar o projeto de destino

1. É apresentada uma lista pendente com os seus projetos do Foundry.
2. Selecione o projeto que utilizou durante o workshop (por exemplo, `workshop-agents`).

### 2.2 Selecionar o ficheiro do agente de contentor

1. Ser-lhe-á pedido que selecione o ponto de entrada do agente.
2. Navegue até `workshop/lab02-multi-agent/PersonalCareerCopilot/` e selecione **`main.py`**.

### 2.3 Configurar os recursos

| Definição | Valor recomendado | Notas |
|---------|------------------|-------|
| **Método de implementação** | **Contentor** (recomendado) ou **Código** | A opção Contentor cria uma imagem Docker; a opção Código carrega o código-fonte num ficheiro ZIP (pré-visualização) |
| **Registo de contentores** | **ACR predefinido** | O Foundry cria e gere um por si |
| **CPU** | `0.5` | Predefinição. Os fluxos de trabalho multiagente não precisam de mais CPU porque as chamadas ao modelo são limitadas por E//S |
| **Memória** | `1.0Gi` | Predefinição. Aumente-a se adicionar ferramentas de processamento de grandes volumes de dados |

---

## Passo 3: Confirmar e implementar

1. O assistente apresenta um resumo da implementação.
2. Reveja e clique em **Confirmar e implementar**.
3. Acompanhe o progresso no VS Code.

### O que acontece durante a implementação

Observe o painel **Saída** do VS Code (e selecione «Microsoft Foundry» na lista pendente):

1. **Compilação do Docker** - Cria o contentor a partir do seu `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Envio do Docker** - Envia a imagem para o ACR (1 a 3 minutos na primeira implementação).

3. **Registo do agente** - O Foundry cria um agente alojado utilizando os `agent.yaml` metadados. O nome do agente é `PersonalCareerCopilot`.

4. **Arranque do contentor** - O contentor é iniciado na infraestrutura gerida do Foundry, com uma identidade gerida pelo sistema.

> **A primeira implementação demora mais tempo** (O Docker envia todas as camadas). As implementações seguintes reutilizam as camadas em cache e são mais rápidas.

### Notas específicas para vários agentes

- **Os quatro agentes estão dentro de um único contentor.** O Foundry vê um único agente alojado. O grafo WorkflowBuilder é executado internamente.
- **As chamadas MCP são efetuadas para o exterior.** O contentor precisa de acesso à Internet para contactar `https://learn.microsoft.com/api/mcp`. A infraestrutura gerida do Foundry proporciona esse acesso por predefinição.
- **[Identidade gerida](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** O Foundry cria automaticamente uma **identidade Entra dedicada para cada agente** para cada agente alojado no momento da implementação. No ambiente alojado, `DefaultAzureCredential` é resolvido automaticamente para esta identidade do agente — não é necessária qualquer configuração manual de identidade gerida.

---

## Passo 4: Verificar o estado da implementação

1. Abra a barra lateral do **Foundry Toolkit** ; (clique no ícone do Foundry Toolkit na Barra de Atividades).
2. No seu projeto, em **Os meus recursos**, clique em **Agentes**, e, em seguida, selecione o separador **Agente alojado** .
3. Clique em **PersonalCareerCopilot** (ou no nome do seu agente).
4. É aberto o **ambiente de teste do agente alojado** no separador **Detalhes** . Verifique **Detalhes da implementação** → **Estado**:

![Ambiente de teste do agente alojado aberto no separador Detalhes, com os Detalhes da implementação a indicar que o estado do agente é Em execução](../../../../../translated_images/pt-PT/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Estado | Significado |
|--------|---------|
| **ativo** | O agente está em execução e pronto para aceitar pedidos |
| **a criar** | O contentor está a ser iniciado (aguarde 30 a 60 segundos) |
| **falhou** | O contentor não foi iniciado (verifique os registos — consulte abaixo) |

> **Nota:** O separador **Detalhes** pode apresentar etiquetas como «Em execução» ou «Iniciado», enquanto o estado da API subjacente utiliza `active`/`creating`. Ambos indicam o mesmo estado.

> **O arranque de um fluxo multiagente demora mais tempo** do que o de um agente único, porque o contentor cria quatro instâncias de agente no arranque. `creating` É normal aguardar até 2 minutos.

---

## Erros comuns de implementação e soluções

### Erro 1: Permissão negada — `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Solução:** Atribua a função **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ao nível do projeto (anteriormente denominada **Azure AI User**) ao nível do **projeto** . Consulte [Módulo 8 - Resolução de problemas](08-troubleshooting.md) para obter instruções passo a passo.

### Erro 2: O Docker não está em execução

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Solução:**
1. Inicie o Docker Desktop.
2. Aguarde até aparecer «Docker Desktop is running».
3. Verifique: `docker info`
4. **Windows:** Certifique-se de que o back-end WSL 2 está ativado nas definições do Docker Desktop.
5. Tente novamente.

### Erro 3: pip install falha durante a compilação do Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Solução:** Verifique se `requirements.txt` corresponde:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Se a compilação continuar a falhar, a rede Docker poderá estar a bloquear o PyPI. Verifique `docker info` as definições de proxy.

### Erro 4: A ferramenta MCP falha no agente alojado

Se o Gap Analyzer deixar de produzir URLs do Microsoft Learn após a implementação:

**Causa principal:** A política de rede poderá bloquear o HTTPS de saída do contentor.

**Solução:**
1. Normalmente, isto não é um problema com a configuração predefinida do Foundry.
2. Se ocorrer, verifique se a rede virtual do projeto Foundry tem um NSG que bloqueia o HTTPS de saída.
3. A ferramenta MCP tem URLs de contingência incorporados, pelo que o agente continuará a produzir resultados (sem URLs em tempo real).

---

### Ponto de verificação

- [ ] O comando de implementação foi concluído sem erros no VS Code
- [ ] O agente aparece no separador **Agente alojado** quando clica em **Agentes** no seu projeto, na barra lateral do Foundry Toolkit
- [ ] O nome do agente é `PersonalCareerCopilot` (ou o nome que escolheu)
- [ ] O estado do contentor apresenta **Iniciado** ou **Em execução**
- [ ] (Se ocorrerem erros) Identificou o erro, aplicou a solução e voltou a implementar com êxito

---

**Anterior:** [05 - Testar localmente](05-test-locally.md) · **Seguinte:** [07 - Verificar no ambiente de teste →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->