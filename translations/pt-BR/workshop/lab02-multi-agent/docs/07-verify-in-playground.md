# Módulo 7 - Verificar no Playground

⏱️ ~10 min

Neste módulo, você testa seu fluxo de trabalho multiagente implantado no VS Code e no Foundry Portal, confirmando que o agente se comporta da mesma forma que nos testes locais.

---

## Por que testar novamente após a implantação?

O ambiente hospedado difere do local em alguns aspectos importantes:

| | Local | Hospedado |
|--|-------|--------|
| **Identidade** | Seu login pessoal (`DefaultAzureCredential`) | Identidade Entra dedicada por agente (provisionada automaticamente no momento da implantação) |
| **Ponto de extremidade** | `http://localhost:8088/responses` | URL gerenciada pelo Foundry Agent Service |
| **Rede** | Sua máquina → Azure OpenAI + MCP | Backbone do Azure (menor latência) |

Uma variável de ambiente configurada incorretamente, um problema de RBAC ou uma chamada de saída do MCP bloqueada apareceria primeiro aqui.

---

## Opção A: testar no Playground do VS Code (recomendado como primeira opção)

### Etapa 1: navegar até seu agente hospedado

1. Clique no ícone do **Foundry Toolkit** na Barra de Atividades.
2. Em **Meus recursos**, clique em **Agentes** no seu projeto, selecione a guia **Agente hospedado** e clique no seu agente.

![Playground do agente hospedado aberto na guia Details, com Deployment Details mostrando o status do agente como Running](../../../../../translated_images/pt-BR/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Etapa 2: verificar o status

1. O **Playground do agente hospedado** abre na guia **Details** .
2. Verifique se **Deployment Details** → **Status** está **ativo** (O VS Code pode exibir "Running" ou "Started"; ambos indicam que o agente está pronto).

### Etapa 3: abrir o Playground

1. Clique na guia **Playground** .
2. Uma janela de chat é aberta em uma guia do VS Code.

### Etapa 4: executar os testes de fumaça

Execute os três testes de fumaça abaixo — o Teste 1 reutiliza o prompt do [Módulo 5](05-test-locally.md). Digite cada mensagem na caixa de entrada do Playground e pressione **Enviar** (ou **Enter**).

#### Teste 1 - Currículo completo + descrição da vaga (fluxo padrão)

Cole o prompt de currículo completo + descrição da vaga do Módulo 5, Teste 1 (Jane Doe + Engenheira sênior de nuvem na Contoso Ltd).

**Esperado:**
- Pontuação de compatibilidade com cálculo detalhado (escala de 100 pontos)
- Seção de habilidades correspondentes
- Seção de habilidades ausentes
- **Um cartão de lacuna por habilidade ausente** com URLs do Microsoft Learn
- Roteiro de aprendizagem com cronograma

#### Teste 2 - Teste rápido curto (entrada mínima)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Esperado:**
- Pontuação de compatibilidade mais baixa (< 40)
- Avaliação honesta com plano de aprendizagem em etapas
- Vários cartões de lacunas (AWS, Kubernetes, Terraform, CI/CD, lacuna de experiência)

#### Teste 3 - Candidato com alta compatibilidade

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Esperado:**
- Pontuação de compatibilidade alta (≥ 80)
- Foco na preparação para entrevistas e no aprimoramento
- Poucos cartões de lacunas ou nenhum
- Cronograma curto com foco na preparação

### Etapa 5: comparar com os resultados locais

Abra suas anotações ou a guia do navegador do Módulo 5 onde você salvou as respostas locais. Para cada teste:

- A resposta tem a **mesma estrutura** (pontuação de compatibilidade, cartões de lacunas, roteiro)?
- Ela segue a **mesma rubrica de pontuação** (detalhamento de 100 pontos)?
- As **URLs do Microsoft Learn** ainda estão presentes nos cartões de lacunas?
- Há **um cartão de lacuna por habilidade ausente** (sem truncamento)?

> **Pequenas diferenças de redação são normais** — o modelo é não determinístico. Concentre-se na estrutura, na consistência da pontuação e no uso da ferramenta MCP.

---

## Opção B: testar no Foundry Portal

O [Foundry Portal](https://ai.azure.com) oferece um playground baseado na Web, útil para compartilhar com colegas de equipe ou partes interessadas.

### Etapa 1: abrir o Foundry Portal

1. Abra o navegador e acesse [https://ai.azure.com](https://ai.azure.com).
2. Entre com a mesma conta do Azure que você usou durante todo o workshop.

### Etapa 2: navegar até seu projeto

1. Na página inicial, procure **Projetos recentes** na barra lateral esquerda.
2. Clique no nome do seu projeto (por exemplo, `workshop-agents`).
3. Se não o encontrar, clique em **Todos os projetos** e procure-o.

### Etapa 3: localizar seu agente implantado

1. Na navegação à esquerda do projeto, clique em **Criar** → **Agentes** (ou procure a seção **Agentes** 122).
2. Você deverá ver uma lista de agentes. Localize o agente implantado (por exemplo, `PersonalCareerCopilot`).
3. Clique no nome do agente para abrir a página de detalhes.

### Etapa 4: abrir o Playground

1. A página do agente abre na guia **Playground** . Se outra guia estiver selecionada, clique em **Playground**.
2. Verifique se o seletor de **Versão** no canto superior direito mostra a versão que você acabou de implantar.
3. Uma interface de chat é aberta.

### Etapa 5: executar os mesmos testes de fumaça

Repita os 3 testes da seção Playground do VS Code acima. Compare cada resposta com os resultados locais (Módulo 5) e os resultados do Playground do VS Code (Opção A acima).

---

## Verificação específica para vários agentes

Além da correção básica, verifique estes comportamentos específicos de vários agentes:

### Execução de ferramentas MCP

| Verificação | Como verificar | Critério de aprovação |
|-------|---------------|----------------|
| Chamadas MCP bem-sucedidas | Os cartões de lacunas contêm `learn.microsoft.com` URLs | URLs reais, não mensagens de fallback |
| Várias chamadas MCP | Cada lacuna de prioridade alta/ou média tem recursos | Não apenas o primeiro cartão de lacuna |
| Fallback do MCP funciona | Se as URLs estiverem ausentes, procure o texto de fallback | O agente ainda produz cartões de lacunas (com ou sem URLs) |

### Coordenação entre agentes

| Verificação | Como verificar | Critério de aprovação |
|-------|---------------|----------------|
| Todos os 4 agentes foram executados | A saída contém a pontuação de compatibilidade E cartões de lacunas | A pontuação vem do MatchingAgent; os cartões, do GapAnalyzer |
| Execução sequencial | O tempo de resposta é razoável (< 2 min) | Se passar de > 3 min, verifique se há erros no log do terminal |
| Integridade do fluxo de dados | Os cartões de lacunas fazem referência às habilidades do relatório de compatibilidade | Nenhuma habilidade inventada que não esteja na descrição da vaga |

---

## Rubrica de validação

Use esta rubrica para avaliar o comportamento hospedado do seu fluxo de trabalho multiagente:

| # | Critérios | Critério de aprovação | Aprovado? |
|---|----------|---------------|-------|
| 1 | **Correção funcional** | O agente responde ao currículo + descrição da vaga com uma pontuação de compatibilidade e análise de lacunas | |
| 2 | **Consistência da pontuação** | A pontuação de compatibilidade usa uma escala de 100 pontos com cálculo detalhado | |
| 3 | **Completude dos cartões de lacunas** | Um cartão por habilidade ausente (sem truncamento ou combinação) | |
| 4 | **Integração de ferramentas MCP** | Os cartões de lacunas incluem URLs reais do Microsoft Learn | |
| 5 | **Consistência estrutural** | A estrutura da saída é igual nas execuções locais e hospedadas | |
| 6 | **Tempo de resposta** | O agente hospedado responde em até 2 minutos para uma avaliação completa | |
| 7 | **Sem erros** | Sem erros HTTP 500, tempos limite ou respostas vazias | |

> Para ser aprovado, é preciso atender aos 7 critérios em todos os 3 testes de fumaça em pelo menos um playground (VS Code ou Portal).

---

## Solução de problemas do Playground

| Sintoma | Causa provável | Correção |
|---------|-------------|-----|
| O Playground não carrega | O contêiner não está no estado `active` state | Volte ao [Módulo 6](06-deploy-to-foundry.md), verifique o status da implantação. Aguarde se `creating` |
| O agente retorna uma resposta vazia | O nome da implantação do modelo não corresponde | Verifique se `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` corresponde ao modelo implantado |
| O agente retorna uma mensagem de erro | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) permissão ausente | Atribua a função **[Foundry User](https://aka.ms/foundry-ext-project-role)** (anteriormente Azure AI User) no escopo do projeto |
| Não há URLs do Microsoft Learn nos cartões de lacunas | A saída do MCP está bloqueada ou o servidor MCP está indisponível | Verifique se o contêiner consegue acessar `learn.microsoft.com`. Consulte [Módulo 8](08-troubleshooting.md) |
| Apenas 1 cartão de lacuna (truncado) | Falta o bloco "CRITICAL" nas instruções do GapAnalyzer | Consulte [Módulo 3, Etapa 2.4](03-configure-agents.md) |
| A pontuação de compatibilidade é muito diferente da local | Modelo ou instruções implantados são diferentes | Compare as `agent.yaml` variáveis de ambiente com as locais `.env`. Implante novamente, se necessário |
| "Agent not found" no Portal | A implantação ainda está sendo propagada ou falhou | Aguarde 2 minutos e atualize. Se ainda não aparecer, implante novamente a partir do [Módulo 6](06-deploy-to-foundry.md) |

---

### Ponto de verificação

- [ ] Agente testado no Playground do VS Code — os 3 testes de fumaça foram aprovados
- [ ] Agente testado no [Foundry Portal](https://ai.azure.com) Playground — os 3 testes de fumaça foram aprovados
- [ ] As respostas são estruturalmente consistentes com os testes locais (pontuação de compatibilidade, cartões de lacunas, roteiro)
- [ ] Há URLs do Microsoft Learn nos cartões de lacunas (A ferramenta MCP funciona no ambiente hospedado)
- [ ] Um cartão de lacuna por habilidade ausente (sem truncamento)
- [ ] Sem erros ou tempos limite durante os testes
- [ ] Rubrica de validação concluída (todos os 7 critérios aprovados)

---

**Anterior:** [06 - Implantar no Foundry](06-deploy-to-foundry.md) · **Próximo:** [08 - Solução de problemas →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->