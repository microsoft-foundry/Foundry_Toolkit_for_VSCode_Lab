# Módulo 5 - Teste localmente

⏱️ ~15 min

Neste módulo, você executará o fluxo de trabalho multiagente localmente, testará com o Agent Inspector e verificará se os quatro agentes e a ferramenta MCP funcionam corretamente antes da implantação.

---

## Etapa 1: Iniciar o servidor de agentes

### Opção A: Usando a tarefa do VS Code (recomendado)

1. Abra `workshop/lab02-multi-agent/PersonalCareerCopilot/` como pasta do VS Code.
2. Pressione `Ctrl+Shift+P` → digite **Tasks: Run Task** → selecione **Run Agent HTTP Server**.
3. A tarefa inicia o servidor com o debugpy conectado na porta `5679` e o agente na porta `8088`.
4. Aguarde a saída mostrar a mensagem de inicialização, seguida pela mensagem de que o próprio servidor está pronto (outras linhas de log aparecem entre elas):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opção B: Usando F5 (modo de depuração)

1. Pressione `F5` → selecione **Debug Local Agent HTTP Server**.
2. O servidor inicia com suporte completo a pontos de interrupção — útil para inspecionar respostas do MCP ou saídas dos agentes.

---

## Etapa 2: Abrir o Agent Inspector

1. Pressione `Ctrl+Shift+P` → digite **Foundry Toolkit: Open Agent Inspector**.
2. O Agent Inspector é aberto como um painel do VS Code conectado a `http://localhost:8088`.
3. Você deverá ver a interface do agente pronta para receber mensagens.

![Agent Inspector aberto e pronto — o Playground exibe a mensagem de boas-vindas](../../../../../translated_images/pt-BR/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Se o Agent Inspector não abrir:** Certifique-se de que o servidor foi totalmente iniciado (e de que você vê o `Running on http://0.0.0.0:8088` log). Se a porta 5679 estiver ocupada, consulte [Módulo 8 - Solução de problemas](08-troubleshooting.md).

---

## Etapa 2b: (Opcional) Abrir o Workflow Visualizer

O Foundry Toolkit inclui um **Workflow Visualizer** em tempo real que mostra como os agentes interagem durante a execução do grafo. Isso é especialmente útil para depurar fluxos de trabalho multiagente.

1. Pressione `Ctrl+Shift+P` → digite **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Uma nova guia do VS Code é aberta, exibindo o grafo de execução ao vivo.
3. À medida que você envia mensagens no Agent Inspector, o visualizador é atualizado automaticamente — os nós verdes indicam agentes concluídos, e as arestas animadas mostram os dados fluindo entre eles.

> **Conflito de porta:** Se a porta do visualizador já estiver em uso, altere-a em Configurações do VS Code → **Extensões** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Etapa 3: Executar testes de fumaça

Execute estes dois testes em ordem. Cada um testa uma parte maior do fluxo de trabalho.

### Teste 1: Currículo básico + descrição da vaga

Cole o seguinte no Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Estrutura esperada da saída:**

A resposta deve conter a saída dos quatro agentes em sequência:

1. **Saída do Resume Parser** - Duas seções identificadas: `[PARSED RESUME]` (perfil do candidato com habilidades agrupadas) e `[JOB DESCRIPTION PASS-THROUGH]` (texto literal da JD que alimenta o JD Agent)
2. **Saída do JD Agent** - Requisitos estruturados, com habilidades obrigatórias separadas das desejáveis
3. **Saída do Matching Agent** - Pontuação de compatibilidade (0-100) com detalhamento, habilidades correspondentes, habilidades ausentes e lacunas
4. **Saída do Gap Analyzer** - Cartões de lacunas individuais para cada habilidade ausente, cada um com URLs do Microsoft Learn

![Agent Inspector exibindo a resposta completa com pontuação de compatibilidade, cartões de lacunas e URLs do Microsoft Learn](../../../../../translated_images/pt-BR/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Painel de resposta do Agent Inspector exibindo recursos de aprendizagem com links do Microsoft Learn](../../../../../translated_images/pt-BR/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### O que verificar no Teste 1

| Verificação | Esperado | Aprovado? |
|-------|----------|-------|
| A resposta contém uma pontuação de compatibilidade | Número entre 0 e 100, com detalhamento | |
| As habilidades correspondentes estão listadas | Python, CI/CD (parcial), etc. | |
| As habilidades ausentes estão listadas | Azure, Kubernetes, Terraform etc. | |
| Há cartões de lacunas para cada habilidade ausente | Um cartão por habilidade | |
| Há URLs do Microsoft Learn | Reais `learn.microsoft.com` links | |
| Nenhuma mensagem de erro na resposta | Saída estruturada e limpa | |

### Teste 2: Caso extremo — candidato com alta compatibilidade

Cole um currículo que corresponda bem à JD para verificar se o GapAnalyzer lida com cenários de alta compatibilidade:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Comportamento esperado:**
- A pontuação de compatibilidade deve ser **80+** (a maioria das habilidades corresponde)
- Os cartões de lacunas devem se concentrar em refinamento/preparação para entrevistas, em vez de aprendizado básico
- As instruções do GapAnalyzer dizem: "Se a compatibilidade >= 80, concentre-se em refinamento/preparação para entrevistas"

---

## Etapa 4: Testar com seus próprios dados (opcional)

Experimente colar seu próprio currículo e uma descrição de vaga real. Isso ajuda a verificar:

- Os agentes lidam com diferentes formatos de currículo (cronológico, funcional, híbrido)
- O JD Agent lida com diferentes estilos de JD (tópicos, parágrafos, estruturado)
- A ferramenta MCP retorna recursos relevantes para habilidades reais
- Os cartões de lacunas são personalizados para seu histórico específico

> **Privacidade - Caminho A (Foundry na nuvem):** O texto do currículo e da JD é enviado à sua implantação do Azure OpenAI para inferência. Ele não é registrado nem armazenado pela infraestrutura do workshop. Use nomes fictícios (por exemplo, "Jane Doe") se preferir.
>
> **Privacidade - Caminho B (Foundry Local):** Todas as inferências dos quatro agentes são executadas inteiramente no seu dispositivo. O texto do seu currículo e da descrição da vaga **nunca sai da sua máquina**. A única chamada externa é a ferramenta MCP buscar recursos de `https://learn.microsoft.com/api/mcp`; essa consulta contém apenas o nome da habilidade, não seus dados pessoais.

---

### Ponto de verificação

- [ ] Servidor iniciado com sucesso na porta `8088` (o log mostra `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector aberto e conectado ao agente
- [ ] Teste 1: Resposta completa com pontuação de compatibilidade e habilidades correspondentes e/habilidades ausentes, cartões de lacunas e URLs do Microsoft Learn
- [ ] Teste 2: Candidato com alta compatibilidade recebe pontuação 80+ e recomendações focadas em refinamento
- [ ] Todos os cartões de lacunas estão presentes (um para cada habilidade ausente, sem truncamento)
- [ ] Nenhum erro ou rastreamento de pilha no terminal do servidor

---

**Anterior:** [04 - Padrões de orquestração](04-orchestration-patterns.md) · **Próximo:** [06 - Implantar no Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->