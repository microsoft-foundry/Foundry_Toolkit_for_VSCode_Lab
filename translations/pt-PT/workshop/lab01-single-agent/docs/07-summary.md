# Módulo 7 - Resumo e próximos passos

⏱️ ~5 min

**Parabéns!** Criou, testou e (se estiver no Percurso A) implementou um agente de IA alojado com o Microsoft Foundry e o Foundry Toolkit para VS Code.

---

## O que criou

Um **"Explica-me como se fosse um executivo"** agente que:
- Recebe relatórios técnicos de incidentes ou atualizações operacionais via HTTP (`POST /responses`)
- Converte-os em resumos executivos em linguagem simples
- Segue um formato de saída estruturado (O que aconteceu / Impacto no negócio / Próximo passo)
- Recusa pedidos fora do tema e tentativas de injeção de prompts
- É executado como agente alojado em contentor no Microsoft Foundry Agent Service

---

## Principais conceitos aprendidos

| Conceito | O que praticou |
|---------|-------------------|
| **Arquitetura do Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Ciclo de vida do agente alojado** | Gerar estrutura → Configurar → Testar localmente → Implementar → Verificar na cloud |
| **Engenharia de prompts do sistema** | Papel, público-alvo, formato de saída, regras, restrições de segurança e exemplos |
| **Diferenças entre execução local e alojada** | Identidade (credencial pessoal vs. identidade gerida), endpoint, percurso de rede |
| **Limites de segurança** | Defesa contra injeção de prompts, respeito pelo papel, tratamento adequado de casos limite |
| **Fluxo de trabalho do Foundry Toolkit** | Criação de projetos, implementação de modelos, geração da estrutura do agente, Agent Inspector, implementação com um clique |

---

## O que concluiu

### Percurso A (subscrição do Foundry)

- [x] Configurou o Foundry Toolkit e criou um projeto Foundry com um modelo implementado
- [x] Gerou a estrutura de um agente alojado com uma estrutura de projeto criada automaticamente
- [x] Escreveu instruções estruturadas para o agente, incluindo regras de segurança
- [x] Testou localmente com 3 cenários funcionais (Agent Inspector)
- [x] Implementou no Foundry Agent Service (num contentor)
- [x] Verificou no ambiente de testes na cloud com 4 testes de casos limite/de segurança

### Percurso B (Foundry Local)

- [x] Configurou o Foundry Toolkit com um endpoint de modelo local
- [x] Gerou a estrutura de um projeto de agente alojado
- [x] Escreveu instruções estruturadas para o agente, incluindo regras de segurança
- [x] Testou localmente com 3 cenários funcionais
- [x] Validou o comportamento do agente sem precisar de recursos da cloud

---

## Próximos passos

### Continue a aprender

| Recurso | Descrição |
|----------|-------------|
| **[Laboratório 02 - Orquestração multiagente](../../lab02-multi-agent/docs/README.md)** | Crie um fluxo de trabalho com 4 agentes (CV → Avaliador de adequação ao emprego) com padrões de orquestração |
| **[Adicione ferramentas ao seu agente](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Ligue APIs, bases de dados ou funções personalizadas através do Tool Catalog |
| **[Adicione conhecimento (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Fundamente o seu agente com documentos, bases de dados vetoriais ou pesquisa do Bing |
| **[Documentação do Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Referência completa da plataforma |
| **[Referência do SDK do Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentação da API para o `agent-framework` pacote |
| **[Novidades do Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Notas de versão e registo de alterações da extensão |

### Ideias para expandir o seu agente

- **Adicione uma ferramenta de data** - Permita que o agente inclua o contexto «à data de hoje» nos resumos
- **Ligue-se a uma base de dados de incidentes** - Obtenha dados reais sobre incidentes através de uma função de ferramenta
- **Adicione uma ferramenta de fundamentação do Bing** - Permita que o agente procure notícias recentes para obter contexto adicional
- **Experimente modelos diferentes** - Compare `gpt-4.1` com `gpt-4.1-mini` a qualidade das respostas
- **Avalie com o Foundry** - Utilize a funcionalidade Avaliações para medir a qualidade do agente em grande escala

### Para utilizadores do Percurso B: atualize para a implementação na cloud

Quando estiver pronto para implementar na cloud:
1. Obtenha uma subscrição do Azure ([azure.microsoft.com/gratuita](https://azure.microsoft.com/free/))
2. Conclua [o Módulo 01, Configuração](01-setup.md#step-2-set-up-based-on-your-access) (crie o projeto, implemente o modelo e atribua funções RBAC)
3. Atualize o seu `.env` com o endpoint do projeto Foundry e o nome da implementação do modelo
4. Continue a partir do [Módulo 05 - Implementar no Foundry](05-deploy-to-foundry.md)

---

## Limpar recursos (opcional)

Se pretender remover os recursos do Azure criados durante este workshop:

### Opção 1: Eliminar o grupo de recursos (remove tudo)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opção 2: Eliminar apenas o agente alojado

1. Abra [ai.azure.com](https://ai.azure.com) → o seu projeto → **Criar** → **Agentes**.
2. Clique no seu agente → clique em **Eliminar**.

### Opção 3: Eliminar a implementação do modelo

1. Na barra lateral do Foundry, expanda o seu projeto → **Modelos**.
2. Clique com o botão direito do rato na implementação do modelo → **Eliminar**.

> **Nota sobre os custos:** Os agentes alojados só têm custos enquanto estão em execução. Se parar ou eliminar o agente, não haverá custos contínuos. A implementação do modelo poderá ter um pequeno custo relativo à capacidade reservada — elimine-a quando já não precisar dela.

---

**Anterior:** [06 - Verificar no ambiente de testes](06-verify-in-playground.md) · **Seguinte:** [08 - Resolução de problemas (Referência) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->