# Módulo 5 - Testar localmente

⏱️ ~15 min

Neste módulo, executa localmente o fluxo de trabalho multiagente, testa-o com o Agent Inspector e verifica se os quatro agentes e a ferramenta MCP funcionam corretamente antes da implementação.

---

## Passo 1: Iniciar o servidor de agentes

### Opção A: Utilizar a tarefa do VS Code (recomendado)

1. Abra `workshop/lab02-multi-agent/PersonalCareerCopilot/` como pasta do VS Code.
2. Prima `Ctrl+Shift+P` → escreva **Tasks: Run Task** → selecione **Run Agent HTTP Server**.
3. A tarefa inicia o servidor com o debugpy associado à porta `5679` e o agente na porta `8088`.
4. Aguarde que o resultado apresente a mensagem de arranque, seguida da própria mensagem de pronto do servidor (outras linhas de registo aparecem entretanto):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opção B: Utilizar F5 (modo de depuração)

1. Prima `F5` → selecione **Debug Local Agent HTTP Server**.
2. O servidor é iniciado com suporte completo para pontos de interrupção — útil para inspecionar respostas MCP ou resultados dos agentes.

---

## Passo 2: Abrir o Agent Inspector

1. Prima `Ctrl+Shift+P` → escreva **Foundry Toolkit: Open Agent Inspector**.
2. O Agent Inspector abre como um painel do VS Code ligado a `http://localhost:8088`.
3. Deverá ver a interface do agente pronta para aceitar mensagens.

![Agent Inspector aberto e pronto — o Playground apresenta a mensagem de boas-vindas](../../../../../translated_images/pt-PT/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Se o Agent Inspector não abrir:** Certifique-se de que o servidor foi totalmente iniciado (verá o `Running on http://0.0.0.0:8088` registo). Se a porta 5679 estiver ocupada, consulte [Módulo 8 - Resolução de problemas](08-troubleshooting.md).

---

## Passo 2b: (Opcional) Abrir o Visualizador de fluxos de trabalho

O Foundry Toolkit inclui um **Visualizador de fluxos de trabalho** em tempo real, que mostra como os agentes interagem durante a execução do grafo. É especialmente útil para depurar fluxos de trabalho multiagente.

1. Prima `Ctrl+Shift+P` → escreva **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. É aberto um novo separador do VS Code com o grafo de execução em tempo real.
3. À medida que envia mensagens no Agent Inspector, o visualizador é atualizado automaticamente — os nós verdes indicam agentes concluídos e as arestas animadas mostram os dados a fluir entre eles.

> **Conflito de portas:** Se a porta do visualizador já estiver a ser utilizada, altere-a em Definições do VS Code → **Extensões** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Passo 3: Executar testes de fumo

Execute estes dois testes por ordem. Cada um testa uma parte progressivamente maior do fluxo de trabalho.

### Teste 1: Currículo básico + descrição da função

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

**Estrutura esperada do resultado:**

A resposta deve conter os resultados dos quatro agentes, por esta ordem:

1. **Resultado do Resume Parser** - Duas secções identificadas: `[PARSED RESUME]` (perfil do candidato com competências agrupadas) e `[JOB DESCRIPTION PASS-THROUGH]` (texto literal da descrição da função que é enviado ao JD Agent)
2. **Resultado do JD Agent** - Requisitos estruturados, com as competências obrigatórias e preferenciais separadas
3. **Resultado do Matching Agent** - Pontuação de compatibilidade (0-100) com discriminação, competências correspondentes, competências em falta e lacunas
4. **Resultado do Gap Analyzer** - Cartões de lacunas individuais para cada competência em falta, cada um com URLs do Microsoft Learn

![Agent Inspector a apresentar a resposta completa, com a pontuação de compatibilidade, cartões de lacunas e URLs do Microsoft Learn](../../../../../translated_images/pt-PT/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Painel de resposta do Agent Inspector a apresentar recursos de aprendizagem com ligações do Microsoft Learn](../../../../../translated_images/pt-PT/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### O que verificar no Teste 1

| Verificação | Esperado | Aprovado? |
|-------|----------|-------|
| A resposta contém uma pontuação de compatibilidade | Número entre 0 e 100, com discriminação | |
| As competências correspondentes estão listadas | Python, CI/CD (parcial), etc. | |
| As competências em falta estão listadas | Azure, Kubernetes, Terraform, etc. | |
| Existem cartões de lacunas para cada competência em falta | Um cartão por competência | |
| Estão presentes URLs do Microsoft Learn | Ligações `learn.microsoft.com` reais | |
| Não há mensagens de erro na resposta | Resultado estruturado e sem erros | |

### Teste 2: Caso extremo - candidato com elevada compatibilidade

Cole um currículo que corresponda de perto à descrição da função para verificar se o GapAnalyzer lida com cenários de elevada compatibilidade:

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
- A pontuação de compatibilidade deve ser **80+** (a maioria das competências corresponde)
- Os cartões de lacunas devem centrar-se no aperfeiçoamento/na preparação para entrevistas, em vez de na aprendizagem dos fundamentos
- As instruções do GapAnalyzer dizem: «Se a pontuação de compatibilidade >= 80, concentre-se no aperfeiçoamento/preparação para entrevistas»

---

## Passo 4: Testar com os seus próprios dados (opcional)

Experimente colar o seu próprio currículo e uma descrição de função real. Isto ajuda a verificar:

- Os agentes lidam com diferentes formatos de currículo (cronológico, funcional, híbrido)
- O JD Agent lida com diferentes estilos de descrição da função (pontos, parágrafos, estruturada)
- A ferramenta MCP devolve recursos relevantes para competências reais
- Os cartões de lacunas são personalizados para o seu perfil específico

> **Privacidade - Caminho A (Foundry na cloud):** O texto do currículo e da descrição da função é enviado para a sua implementação do Azure OpenAI para inferência. Não é registado nem armazenado pela infraestrutura do workshop. Utilize nomes fictícios (por exemplo, «Jane Doe») se preferir.
>
> **Privacidade - Caminho B (Foundry Local):** As inferências dos quatro agentes são executadas inteiramente no seu dispositivo. O texto do seu currículo e da descrição da função **nunca sai do seu computador**. A única chamada de saída é a da ferramenta MCP, que obtém recursos de `https://learn.microsoft.com/api/mcp`; essa consulta contém apenas o nome da competência, não os seus dados pessoais.

---

### Ponto de verificação

- [ ] Servidor iniciado com êxito na porta `8088` (o registo apresenta `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector aberto e ligado ao agente
- [ ] Teste 1: Resposta completa com pontuação de compatibilidade e competências correspondentes/competências em falta, cartões de lacunas e URLs do Microsoft Learn
- [ ] Teste 2: O candidato com elevada compatibilidade obtém uma pontuação de 80+ e recomendações centradas no aperfeiçoamento
- [ ] Todos os cartões de lacunas presentes (um por competência em falta, sem truncagem)
- [ ] Sem erros nem rastos de pilha no terminal do servidor

---

**Anterior:** [04 - Padrões de orquestração](04-orchestration-patterns.md) · **Seguinte:** [06 - Implementar no Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->