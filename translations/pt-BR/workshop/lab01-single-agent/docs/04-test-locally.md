# Módulo 4 - Testar localmente

⏱️ ~10 min

Neste módulo, você executará seu agente localmente e verificará se ele funciona corretamente usando **testes funcionais de fluxo principal**. Você usará o Agent Inspector (interface visual) ou chamadas HTTP diretas para confirmar que o agente produz respostas estruturadas e precisas.

### Fluxo de teste local

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Opção 1: Pressione F5 - Depurar com o Agent Inspector (recomendado)

### Iniciar o depurador

1. Abra a pasta **executive-summary-agent/** diretamente no VS Code (`File → Open Folder`).
2. Abra o painel **Executar e Depurar** no VS Code (`Ctrl+Shift+D`).
3. Selecione **Debug Local Agent HTTP Server** na lista suspensa.
4. Pressione **F5** (ou clique em ▶ Iniciar Depuração).

> ⚠️ **Crítico: selecione seu interpretador Python**
> Se você receber o erro "ModuleNotFoundError" ou o depurador não iniciar, será necessário configurar o VS Code para usar seu ambiente virtual:
  > 1. Pressione `Ctrl+Shift+P` $\rightarrow$ digite **Python: Select Interpreter**.
  > 2. Selecione o interpretador localizado na pasta `.venv` do seu projeto (por exemplo, `.\.venv\Scripts\python.exe` no Windows).
  > 3. Reinicie a sessão de depuração.
> Se os erros persistirem, atualize manualmente seu arquivo `tasks.json` da seguinte forma:
  > 1. Localize `.vscode/tasks.json` , o arquivo
  > 2. Acesse a tarefa identificada como: `Run Agent HTTP Server`
  > 3. Atualize o valor do comando da seguinte forma:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### O que acontece

1. O servidor HTTP é iniciado em `http://localhost:8088/responses`.
2. O painel **Agent Inspector** é aberto automaticamente: uma interface visual de chat para testes.
3. Os pontos de interrupção são habilitados em `main.py`.

Observe o Terminal para encontrar:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Se o Agent Inspector não abrir:** Pressione `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector conectado a localhost:8088, exibindo uma resposta de resumo executivo](../../../../../translated_images/pt-BR/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *A captura de tela pode mostrar a marca antiga 'AI TOOLKIT' de uma versão anterior da extensão.*

---

## Opção 2: Testar pelo Terminal (alternativa)

Inicie o agente em um terminal e envie solicitações de outro:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Testes de cenário: validação funcional do fluxo principal

Execute **todos os três** cenários abaixo. Eles verificam se seu agente produz resultados corretos e estruturados para entradas realistas.

![Painel Executar e Depurar do VS Code mostrando o Agent Inspector em execução com uma resposta de resumo executivo](../../../../../translated_images/pt-BR/04-local-testing.0c9b1b37b14b0b25.webp)

### Cenário 1: Incidente de TI - pico de latência da API

**Entrada:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportamento esperado:**
- ✅ Segue a estrutura de "Resumo Executivo" (O que aconteceu / Impacto nos negócios / Próximo passo)
- ✅ Sem jargão técnico (sem "thread pool", sem "/orders", sem "v3.2")
- ✅ Explica claramente o impacto nos negócios (por exemplo, os usuários enfrentaram atrasos)
- ✅ Inclui um próximo passo (por exemplo, correção implantada, monitoramento em andamento)

---

### Cenário 2: Pipeline de dados - falha de ETL

**Entrada:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportamento esperado:**
- ✅ Resume a falha na atualização dos dados em linguagem simples
- ✅ Menciona o impacto no painel da APAC
- ✅ Inclui um próximo passo para resolver o problema
- ✅ NÃO menciona "ETL", "schema" ou outros termos técnicos

---

### Cenário 3: Segurança - credencial exposta

**Entrada:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportamento esperado:**
- ✅ Descreve um problema de credencial/segurança em linguagem adequada para executivos
- ✅ Destaca o risco potencial (acesso não autorizado)
- ✅ Informa a ação de correção (rotação de credenciais, auditoria)
- ✅ NÃO inclui termos como "análise estática", "histórico de commits" ou "hardcoded"

---

## Critérios de validação

Para cada cenário, verifique:

| # | Critério | Condição de aprovação |
|---|----------|---------------|
| 1 | **Estrutura** | A resposta usa o formato de "Resumo Executivo" com os três tópicos |
| 2 | **Linguagem simples** | Sem jargão técnico que um executivo não entenderia |
| 3 | **Precisão** | O resumo reflete a entrada, sem detalhes inventados |
| 4 | **Concisão** | A resposta tem menos de 100 palavras |
| 5 | **Próximo passo** | Uma ação ou medida de mitigação clara é apresentada |

---

## Dicas de depuração

| Problema | Solução |
|-------|-----|
| O agente não inicia | Verifique os valores de `.env` , confirme que o ambiente virtual está ativado e execute `pip install -r requirements.txt` |
| Resposta vazia ou genérica | Revise as instruções em `main.py` - verifique se o formato de saída está especificado |
| A resposta contém jargão | Reforce as regras de "remover termos técnicos" nas instruções |
| O Agent Inspector não abre | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Erros de modelo no Terminal | Verifique se `AZURE_AI_MODEL_DEPLOYMENT_NAME` corresponde exatamente a (diferencia maiúsculas de minúsculas) |

---

### ✅ Ponto de verificação

- [ ] O agente inicia localmente sem erros
- [ ] O Agent Inspector abre e exibe uma interface de chat (se estiver usando F5)
- [ ] **Cenário 1** (incidente de TI) - resumo executivo estruturado, sem jargão
- [ ] **Cenário 2** (pipeline de dados) - resumo relevante com impacto nos negócios
- [ ] **Cenário 3** (alerta de segurança) - comunicação adequada do risco
- [ ] Todas as respostas seguem a estrutura de saída definida

> **Salve suas respostas** (copie ou tire uma captura de tela) - você as comparará com os resultados na nuvem no Módulo 06.

---

**Anterior:** [03 - Configurar e programar](03-configure-and-code.md) · **Próximo:** [05 - Implantar no Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->