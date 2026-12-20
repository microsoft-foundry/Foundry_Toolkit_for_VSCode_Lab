# Módulo 7 - Verificar no Playground

⏱️ ~10 min

Neste módulo, testa o teu fluxo de trabalho multiagente implementado no VS Code e no Foundry Portal, confirmando que o agente se comporta da mesma forma que nos testes locais.

---

## Porquê testar novamente depois da implementação?

O ambiente alojado difere do ambiente local em alguns aspetos importantes:

| | Local | Alojado |
|--|-------|--------|
| **Identidade** | A tua conta pessoal (`DefaultAzureCredential`) | Identidade Entra dedicada por agente (aprovisionada automaticamente no momento da implementação) |
| **Ponto final** | `http://localhost:8088/responses` | URL gerido pelo Foundry Agent Service |
| **Rede** | O teu computador → Azure OpenAI + MCP | Rede principal do Azure (latência inferior) |

Uma variável de ambiente mal configurada, um problema de RBAC ou uma chamada de saída MCP bloqueada seriam detetados aqui primeiro.

---

## Opção A: testar no Playground do VS Code (recomendado como primeiro passo)

### Passo 1: aceder ao agente alojado

1. Clica no ícone do **Foundry Toolkit** na Barra de Atividades.
2. Em **Os meus recursos**, clica em **Agentes** no teu projeto e seleciona o separador **Agente alojado** e, em seguida, clica no teu agente.

![Playground do agente alojado aberto no separador Details, com Deployment Details a mostrar o estado do agente como Running](../../../../../translated_images/pt-PT/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Passo 2: verificar o estado

1. O **Playground do agente alojado** abre no separador **Details** .
2. Confirma que **Deployment Details** → **Status** está **ativo** (O VS Code pode apresentar "Running" ou "Started" - ambos indicam que está pronto).

### Passo 3: abrir o Playground

1. Clica no separador **Playground** .
2. Abre-se uma janela de chat num separador do VS Code.

### Passo 4: executar os testes rápidos

Executa os três testes rápidos abaixo - o Teste 1 reutiliza o pedido do [Módulo 5](05-test-locally.md). Escreve cada mensagem na caixa de entrada do Playground e prime **Enviar** (ou **Enter**).

#### Teste 1 - CV completo + JD (fluxo padrão)

Cola o pedido de CV completo + JD do Módulo 5, Teste 1 (Jane Doe + Engenheiro Sénior de Cloud na Contoso Ltd).

**Esperado:**
- Pontuação de adequação com cálculo detalhado (escala de 100 pontos)
- Secção Competências correspondentes
- Secção Competências em falta
- **Um cartão de lacuna por cada competência em falta** com URLs do Microsoft Learn
- Roteiro de aprendizagem com cronograma

#### Teste 2 - teste rápido curto (entrada mínima)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Esperado:**
- Pontuação de adequação inferior (< 40)
- Avaliação honesta com percurso de aprendizagem faseado
- Vários cartões de lacunas (AWS, Kubernetes, Terraform, CI/CD, lacuna de experiência)

#### Teste 3 - candidato com elevada adequação

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Esperado:**
- Pontuação de adequação elevada (≥ 80)
- Foco na preparação para a entrevista e no aperfeiçoamento
- Poucos ou nenhuns cartões de lacunas
- Cronograma curto, centrado na preparação

### Passo 5: comparar com os resultados locais

Abre as tuas notas ou o separador do browser do Módulo 5 onde guardaste as respostas locais. Para cada teste:

- A resposta tem a **mesma estrutura** (pontuação de adequação, cartões de lacunas, roteiro)?
- Segue a **mesma grelha de avaliação** (discriminação dos 100 pontos)?
- Os **URLs do Microsoft Learn** continuam presentes nos cartões de lacunas?
- Existe **um cartão de lacuna por cada competência em falta** (sem truncagem)?

> **É normal haver pequenas diferenças de formulação** - o modelo não é determinístico. Concentra-te na estrutura, na consistência da avaliação e na utilização das ferramentas MCP.

---

## Opção B: testar no Foundry Portal

O [Foundry Portal](https://ai.azure.com) disponibiliza um Playground baseado na Web, útil para partilhar com colegas ou partes interessadas.

### Passo 1: abrir o Foundry Portal

1. Abre o browser e navega para [https://ai.azure.com](https://ai.azure.com).
2. Inicia sessão com a mesma conta do Azure que tens utilizado ao longo do workshop.

### Passo 2: aceder ao projeto

1. Na página inicial, procura **Projetos recentes** na barra lateral esquerda.
2. Clica no nome do teu projeto (por exemplo, `workshop-agents`).
3. Se não o encontrares, clica em **Todos os projetos** e procura-o.

### Passo 3: localizar o agente implementado

1. Na navegação à esquerda do projeto, clica em **Criar** → **Agentes** (ou procura a secção **Agentes** secção).
2. Deverás ver uma lista de agentes. Localiza o agente que implementaste (por exemplo, `PersonalCareerCopilot`).
3. Clica no nome do agente para abrir a respetiva página de detalhes.

### Passo 4: abrir o Playground

1. A página do agente abre no separador **Playground** . Se estiver selecionado outro separador, clica em **Playground**.
2. Confirma que o seletor de **Versão** no canto superior direito apresenta a versão que acabaste de implementar.
3. Abre-se uma interface de chat.

### Passo 5: executar os mesmos testes rápidos

Repete os 3 testes da secção Playground do VS Code acima. Compara cada resposta com os resultados locais (Módulo 5) e os resultados do Playground do VS Code (Opção A acima).

---

## Verificações específicas para vários agentes

Para além da correção básica, verifica estes comportamentos específicos de vários agentes:

### Execução de ferramentas MCP

| Verificação | Como verificar | Condição de aprovação |
|-------|---------------|----------------|
| As chamadas MCP são bem-sucedidas | Os cartões de lacunas contêm `learn.microsoft.com` URLs | URLs reais, não mensagens alternativas |
| Várias chamadas MCP | Cada lacuna de prioridade Alta/ou Média tem recursos | Não apenas o primeiro cartão de lacuna |
| A alternativa MCP funciona | Se faltarem URLs, verifica se existe texto alternativo | O agente continua a gerar cartões de lacunas (com ou sem URLs) |

### Coordenação dos agentes

| Verificação | Como verificar | Condição de aprovação |
|-------|---------------|----------------|
| Os 4 agentes foram executados | O resultado contém a pontuação de adequação E os cartões de lacunas | A pontuação provém do MatchingAgent e os cartões do GapAnalyzer |
| Execução sequencial | O tempo de resposta é razoável (< 2 min) | Se demorar > 3 min, procura erros no registo do terminal |
| Integridade do fluxo de dados | Os cartões de lacunas referem competências do relatório de correspondência | Não há competências inventadas que não constem da JD |

---

## Grelha de validação

Utiliza esta grelha para avaliar o comportamento do teu fluxo de trabalho multiagente no ambiente alojado:

| # | Critérios | Condição de aprovação | Aprovado? |
|---|----------|---------------|-------|
| 1 | **Correção funcional** | O agente responde ao CV + JD com uma pontuação de adequação e uma análise de lacunas | |
| 2 | **Consistência da avaliação** | A pontuação de adequação utiliza uma escala de 100 pontos com cálculo detalhado | |
| 3 | **Integridade dos cartões de lacunas** | Um cartão por cada competência em falta (sem truncagem nem combinação) | |
| 4 | **Integração de ferramentas MCP** | Os cartões de lacunas incluem URLs reais do Microsoft Learn | |
| 5 | **Consistência estrutural** | A estrutura do resultado é igual nas execuções locais e alojadas | |
| 6 | **Tempo de resposta** | O agente alojado responde no prazo de 2 minutos para uma avaliação completa | |
| 7 | **Sem erros** | Sem erros HTTP 500, tempos limite ou respostas vazias | |

> Considera-se que houve aprovação quando todos os 7 critérios são cumpridos nos 3 testes rápidos, em pelo menos um Playground (do VS Code ou do Portal).

---

## Resolução de problemas do Playground

| Sintoma | Causa provável | Solução |
|---------|-------------|-----|
| O Playground não carrega | O contentor não está no estado `active` state | Regressa ao [Módulo 6](06-deploy-to-foundry.md), verifica o estado da implementação. Aguarda se `creating` |
| O agente devolve uma resposta vazia | O nome da implementação do modelo não corresponde | Verifica se `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` corresponde ao modelo implementado |
| O agente devolve uma mensagem de erro | [Falta a permissão de](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Atribui a função **[Foundry User](https://aka.ms/foundry-ext-project-role)** (anteriormente Azure AI User) ao âmbito do projeto |
| Não há URLs do Microsoft Learn nos cartões de lacunas | As chamadas de saída MCP estão bloqueadas ou o servidor MCP está indisponível | Verifica se o contentor consegue aceder a `learn.microsoft.com`. Consulta [Módulo 8](08-troubleshooting.md) |
| Apenas 1 cartão de lacuna (truncado) | Falta nas instruções do GapAnalyzer o bloco "CRITICAL" | Consulta [Módulo 3, Passo 2.4](03-configure-agents.md) |
| A pontuação de adequação difere muito da local | Foi implementado um modelo ou conjunto de instruções diferente | Compara as `agent.yaml` variáveis de ambiente com as locais `.env`. Volta a implementar, se necessário |
| "Agent not found" no Portal | A implementação ainda está a ser propagada ou falhou | Aguarda 2 minutos e atualiza a página. Se continuar a não aparecer, volta a implementar a partir do [Módulo 6](06-deploy-to-foundry.md) |

---

### Ponto de verificação

- [ ] Agente testado no Playground do VS Code - os 3 testes rápidos foram aprovados
- [ ] Agente testado no [Foundry Portal](https://ai.azure.com) Playground - os 3 testes rápidos foram aprovados
- [ ] As respostas são estruturalmente consistentes com os testes locais (pontuação de adequação, cartões de lacunas, roteiro)
- [ ] Os cartões de lacunas incluem URLs do Microsoft Learn (A ferramenta MCP funciona no ambiente alojado)
- [ ] Um cartão de lacuna por cada competência em falta (sem truncagem)
- [ ] Sem erros ou tempos limite durante os testes
- [ ] Grelha de validação concluída (os 7 critérios foram aprovados)

---

**Anterior:** [06 - Implementar no Foundry](06-deploy-to-foundry.md) · **Seguinte:** [08 - Resolução de problemas →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->