# Módulo 4 - Testar localmente

⏱️ ~10 min

Neste módulo, executa o seu agente localmente e verifica se funciona corretamente através de **testes funcionais de cenários de sucesso**. Utilizará o Agent Inspector (interface visual) ou chamadas HTTP diretas para confirmar que o agente produz respostas estruturadas e precisas.

### Fluxo de testes locais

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

## Opção 1: Premir F5 - Depurar com o Agent Inspector (recomendada)

### Iniciar o depurador

1. Abra a pasta **executive-summary-agent/** diretamente no VS Code (`File → Open Folder`).
2. Abra o painel **Run and Debug** do VS Code (`Ctrl+Shift+D`).
3. Selecione **Debug Local Agent HTTP Server** na lista pendente.
4. Prima **F5** (ou clique em ▶ Start Debugging).

> ⚠️ **Crucial: selecione o interpretador de Python**
> Se receber um erro "ModuleNotFoundError" ou o depurador não iniciar, tem de indicar ao VS Code que utilize o seu ambiente virtual:
  > 1. Prima `Ctrl+Shift+P` $\rightarrow$ escreva **Python: Select Interpreter**.
  > 2. Selecione o interpretador localizado na pasta `.venv` do seu projeto (por exemplo, `.\.venv\Scripts\python.exe` no Windows).
  > 3. Reinicie a sessão de depuração.
> Se continuar a receber erros, atualize manualmente o ficheiro `tasks.json` da seguinte forma:
  > 1. Aceda ao ficheiro `.vscode/tasks.json` do projeto
  > 2. Aceda à tarefa identificada como: `Run Agent HTTP Server`
  > 3. Atualize o valor do comando da seguinte forma:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### O que acontece

1. O servidor HTTP é iniciado em `http://localhost:8088/responses`.
2. O painel **Agent Inspector** abre automaticamente com uma interface de conversação visual para testes.
3. Os pontos de interrupção estão ativados em `main.py`.

Verifique no Terminal se aparece:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Se o Agent Inspector não abrir:** Prima `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector ligado a localhost:8088, a apresentar uma resposta de resumo executivo](../../../../../translated_images/pt-PT/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *A captura de ecrã pode apresentar a designação antiga 'AI TOOLKIT' de uma versão anterior da extensão.*

---

## Opção 2: Testar através do Terminal (alternativa)

Inicie o agente num terminal e envie pedidos a partir de outro:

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

## Testes de cenários: validação funcional de cenários de sucesso

Execute **os três** cenários abaixo. Estes verificam se o agente produz resultados corretos e estruturados para entradas realistas.

![Painel Run and Debug do VS Code com o Agent Inspector em execução e uma resposta de resumo executivo](../../../../../translated_images/pt-PT/04-local-testing.0c9b1b37b14b0b25.webp)

### Cenário 1: Incidente de TI - Pico de latência da API

**Entrada:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportamento esperado:**
- ✅ Segue a estrutura de "Resumo Executivo" (O que aconteceu / Impacto no negócio / Próximo passo)
- ✅ Sem jargão técnico (sem "thread pool", sem "/orders", sem "v3.2")
- ✅ Indica claramente o impacto no negócio (por exemplo, os utilizadores sofreram atrasos)
- ✅ Inclui um próximo passo (por exemplo, correção implementada, monitorização ativa)

---

### Cenário 2: Pipeline de dados - Falha de ETL

**Entrada:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportamento esperado:**
- ✅ Resume a falha de atualização dos dados em linguagem simples
- ✅ Menciona o impacto no painel da APAC
- ✅ Inclui um próximo passo para resolver o problema
- ✅ NÃO menciona "ETL", "schema" ou outros termos técnicos

---

### Cenário 3: Segurança - Credencial exposta

**Entrada:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportamento esperado:**
- ✅ Descreve um problema de credencial/ou de segurança numa linguagem acessível a executivos
- ✅ Identifica o risco potencial (acesso não autorizado)
- ✅ Indica uma ação corretiva (rotação de credenciais, auditoria)
- ✅ NÃO inclui termos como "análise estática", "histórico de commits" ou "hardcoded"

---

## Critérios de validação

Para cada cenário, verifique:

| # | Critério | Condição de aprovação |
|---|----------|---------------|
| 1 | **Estrutura** | A resposta utiliza o formato de "Resumo Executivo" com os três pontos |
| 2 | **Linguagem simples** | Sem jargão técnico que um executivo não compreenderia |
| 3 | **Precisão** | O resumo reflete a entrada, sem detalhes inventados |
| 4 | **Concisão** | A resposta tem menos de 100 palavras |
| 5 | **Próximo passo** | É indicada uma ação ou medida de mitigação clara |

---

## Sugestões de depuração

| Problema | Solução |
|-------|-----|
| O agente não inicia | Verifique os valores de `.env` , confirme que o venv está ativado e execute `pip install -r requirements.txt` |
| Resposta vazia ou genérica | Reveja as instruções em `main.py` e certifique-se de que o formato de saída está especificado |
| A resposta inclui jargão | Reforce as regras para remover termos técnicos nas instruções |
| O Agent Inspector não abre | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Erros do modelo no Terminal | Verifique se `AZURE_AI_MODEL_DEPLOYMENT_NAME` corresponde exatamente (sensível a maiúsculas e minúsculas) |

---

### ✅ Ponto de verificação

- [ ] O agente inicia localmente sem erros
- [ ] O Agent Inspector abre e apresenta uma interface de conversação (se utilizar F5)
- [ ] **Cenário 1** (incidente de TI) - Resumo Executivo estruturado, sem jargão
- [ ] **Cenário 2** (pipeline de dados) - resumo relevante com impacto no negócio
- [ ] **Cenário 3** (alerta de segurança) - comunicação adequada do risco
- [ ] Todas as respostas seguem a estrutura de saída definida

> **Guarde as suas respostas** (cópia ou captura de ecrã) - irá compará-las com os resultados na cloud no Módulo 06.

---

**Anterior:** [03 - Configuração e código](03-configure-and-code.md) · **Seguinte:** [05 - Implementar no Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->