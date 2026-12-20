# Módulo 7 - Resumo e próximos passos

⏱️ ~5 min

**Parabéns!** Você criou, testou e (se estiver no Caminho A) implantou um agente de IA hospedado usando o Microsoft Foundry e o Foundry Toolkit para VS Code.

---

## O que você criou

Um **"Explique como se eu fosse um executivo"** agente que:
- Recebe relatórios técnicos de incidentes ou atualizações operacionais via HTTP (`POST /responses`)
- Transforma-os em resumos executivos em linguagem simples
- Segue um formato de saída estruturado (O que aconteceu / Impacto nos negócios / Próxima etapa)
- Recusa solicitações fora do tópico e tentativas de injeção de prompt
- É executado como um agente hospedado em contêiner no Microsoft Foundry Agent Service

---

## Principais conceitos aprendidos

| Conceito | O que você praticou |
|---------|-------------------|
| **Arquitetura do Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Ciclo de vida do agente hospedado** | Estruturar → Configurar → Testar localmente → Implantar → Verificar na nuvem |
| **Engenharia de prompts do sistema** | Função, público-alvo, formato de saída, regras, restrições de segurança e exemplos |
| **Diferenças entre execução local e hospedada** | Identidade (credencial pessoal versus identidade gerenciada), ponto de extremidade, caminho de rede |
| **Limites de segurança** | Defesa contra injeção de prompt, adesão à função e tratamento adequado de casos extremos |
| **Fluxo de trabalho do Foundry Toolkit** | Criação de projetos, implantação de modelos, estruturação de agentes, Agent Inspector e implantação com um clique |

---

## O que você concluiu

### Caminho A (Assinatura do Foundry)

- [x] Configurou o Foundry Toolkit e criou um projeto do Foundry com um modelo implantado
- [x] Estruturou um agente hospedado com uma estrutura de projeto gerada automaticamente
- [x] Escreveu instruções estruturadas para o agente, incluindo regras de segurança
- [x] Testou localmente com 3 cenários funcionais (Agent Inspector)
- [x] Implantou no Foundry Agent Service (em contêiner)
- [x] Verificou na área de testes da nuvem com 4 testes de segurança de/casos extremos

### Caminho B (Foundry Local)

- [x] Configurou o Foundry Toolkit com um ponto de extremidade de modelo local
- [x] Estruturou um projeto de agente hospedado
- [x] Escreveu instruções estruturadas para o agente, incluindo regras de segurança
- [x] Testou localmente com 3 cenários funcionais
- [x] Validou o comportamento do agente sem precisar de recursos na nuvem

---

## Próximas etapas

### Continue aprendendo

| Recurso | Descrição |
|----------|-------------|
| **[Laboratório 02 - Orquestração de vários agentes](../../lab02-multi-agent/docs/README.md)** | Crie um fluxo de trabalho com 4 agentes (Currículo → Avaliador de compatibilidade com a vaga) com padrões de orquestração |
| **[Adicione ferramentas ao seu agente](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Conecte APIs, bancos de dados ou funções personalizadas por meio do Catálogo de Ferramentas |
| **[Adicione conhecimento (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Fundamente seu agente com documentos, armazenamentos de vetores ou pesquisa do Bing |
| **[Documentação do Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Referência completa da plataforma |
| **[Referência do SDK do Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentação da API do `agent-framework` pacote |
| **[Novidades do Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Notas de versão e registro de alterações da extensão |

### Ideias para expandir seu agente

- **Adicione uma ferramenta de data** - Permita que o agente inclua o contexto "na data de hoje" nos resumos
- **Conecte-se a um banco de dados de incidentes** - Obtenha detalhes reais de incidentes por meio de uma função de ferramenta
- **Adicione uma ferramenta de fundamentação do Bing** - Permita que o agente pesquise notícias recentes para obter contexto adicional
- **Experimente modelos diferentes** - Compare `gpt-4.1` com `gpt-4.1-mini` a qualidade das respostas
- **Avalie com o Foundry** - Use o recurso Avaliações para medir a qualidade do agente em grande escala

### Para usuários do Caminho B: atualize para a implantação na nuvem

Quando estiver pronto para implantar na nuvem:
1. Obtenha uma assinatura do Azure ([azure.microsoft.com/gratuita](https://azure.microsoft.com/free/))
2. Conclua [Módulo 01, Configuração](01-setup.md#step-2-set-up-based-on-your-access) (criar projeto, implantar modelo e atribuir RBAC)
3. Atualize seu `.env` com o ponto de extremidade do projeto do Foundry e o nome da implantação do modelo
4. Continue a partir do [Módulo 05 - Implantar no Foundry](05-deploy-to-foundry.md)

---

## Limpar recursos (opcional)

Se quiser remover os recursos do Azure criados durante este workshop:

### Opção 1: Excluir o grupo de recursos (remove tudo)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opção 2: Excluir somente o agente hospedado

1. Abra [ai.azure.com](https://ai.azure.com) → seu projeto → **Criar** → **Agentes**.
2. Clique no seu agente → clique em **Excluir**.

### Opção 3: Excluir a implantação do modelo

1. Na barra lateral do Foundry, expanda seu projeto → **Modelos**.
2. Clique com o botão direito do mouse na implantação do modelo → **Excluir**.

> **Observação sobre custos:** Os agentes hospedados só geram custos enquanto estão em execução. Se você parar ou excluir o agente, não haverá cobranças contínuas. A implantação do modelo pode gerar uma pequena cobrança pela capacidade reservada — exclua-a se não for mais usá-la.

---

**Anterior:** [06 - Verificar na área de testes](06-verify-in-playground.md) · **Próximo:** [08 - Solução de problemas (Referência) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->