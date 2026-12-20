# Como apresentar esta sessão

Obrigado por apresentar esta sessão!

Antes de apresentar o workshop:

1. Leia este documento e todos os recursos incluídos na íntegra.
2. Veja a gravação da apresentação da sessão e o guia completo do workshop.
3. Percorra ambos os laboratórios práticos do princípio ao fim no seu próprio computador **pelo menos uma vez** antes do evento.
4. Valide o seu projeto Microsoft Foundry, as implementações de modelos e as quotas.
5. Contacte o responsável pela manutenção se algo não estiver claro.

---

## Resumo dos ficheiros

| Recurso                      | Ligação                                                                             | Descrição                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Apresentação de diapositivos do workshop           | [Apresentação do workshop](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Diapositivos desta sessão, com notas para o apresentador e vídeos de demonstração incorporados        |
| Gravação da apresentação da sessão    | _A fornecer pelo responsável pela manutenção_                                               | Gravação da introdução ao workshop e da apresentação dos diapositivos                                              |
| Gravação completa do workshop | _A fornecer pelo responsável pela manutenção_                                               | Gravação completa de ambos os laboratórios, na perspetiva de um participante                              |
| Documentação do workshop        | [Repositório](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repositório de origem, ficheiros README dos laboratórios e módulos passo a passo                                       |
| Laboratório 01 - agente único         | [Laboratório 01](../workshop/lab01-single-agent/README.md)                               | Laboratório prático: criar, testar e implementar o *Explica-me como se fosse um executivo* agente alojado     |
| Laboratório 02 - fluxo de trabalho multiagente | [Laboratório 02](../workshop/lab02-multi-agent/README.md)                                | Laboratório prático: criar o fluxo de trabalho de 4 agentes *Avaliador de compatibilidade entre currículo e emprego* fluxo de trabalho                     |
| Demonstração 1: agente executivo             | [Agente do Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demonstração do Laboratório 01: traduzir jargão técnico num resumo executivo                          |
| Demonstração 2: avaliador de compatibilidade entre currículo e emprego | [Copiloto de carreira pessoal](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demonstração do Laboratório 02: fluxo de trabalho de 4 agentes que avalia a compatibilidade entre currículo e emprego e gera recomendações     |

> **Nota para formadores:** As ligações para os diapositivos e os vídeos serão adicionadas assim que as gravações forem publicadas. Até lá, contacte o responsável pela manutenção (consulte [Contactos](#contacts)) para obter os recursos mais recentes.

---

## Introdução

Este workshop ensina os programadores a criar, testar e implementar agentes de IA no **Microsoft Foundry Agent Service** como **agentes alojados** inteiramente a partir do VS Code, utilizando a extensão **Microsoft Foundry Toolkit** .

O workshop está dividido em várias secções, incluindo diapositivos, **2 demonstrações ao vivo**, e **2 laboratórios práticos**.

### Duração

#### Apresentação completa (cerca de 2 horas)

| Hora            | Descrição                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introdução: agentes alojados, Foundry Agent Service e o conjunto de ferramentas         |
| 10:00 - 20:00   | Demonstração: agente executivo, do princípio ao fim                                     |
| 20:00 - 60:00   | Laboratório 01 - agente único (criar, testar localmente, implementar e utilizar o playground)     |
| 60:00 - 110:00  | Laboratório 02 - fluxo de trabalho multiagente (Avaliador de compatibilidade entre currículo e emprego)         |
| 110:00 - 120:00 | Conclusão, perguntas e respostas e recursos para continuar a aprender                       |

#### Apresentação abreviada (cerca de 75 minutos)

| Hora          | Descrição                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introdução e visão geral                                           |
| 10:00 - 20:00 | Demonstração: agente executivo                                        |
| 20:00 - 70:00 | Apenas o Laboratório 01 (indique o Laboratório 02 aos participantes para realizarem ao seu próprio ritmo)        |
| 70:00 - 75:00 | Conclusão e perguntas e respostas                                              |

### Preparação

| Recurso                       | Ligação                                                                                          | Descrição                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentação do workshop         | [Repositório](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentação do workshop e código-fonte                 |
| Instruções do Laboratório 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laboratório prático: agente alojado único                 |
| Instruções do Laboratório 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laboratório prático: fluxo de trabalho multiagente                |
| Lista de verificação dos pré-requisitos        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Ferramentas, contas e acesso ao Azure necessários        |
| Guia de início rápido dos agentes alojados (azd) | [Saiba mais](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Guia de início rápido oficial para implementar um agente alojado com `azd` |
| Disponibilidade regional dos agentes alojados | [Saiba mais](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Regiões suportadas para agentes alojados (pré-visualização)     |

### Pré-requisitos para formadores

Antes de apresentar a sessão, certifique-se de que tem:

- Uma **subscrição do Azure** com permissão para criar recursos (Proprietário ou Contribuidor num grupo de recursos).
- Acesso a um **projeto Microsoft Foundry** numa [região que suporte agentes alojados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Quota para **gpt-4.1** (ou **gpt-4.1-mini**) no seu projeto Foundry.
- As seguintes ferramentas instaladas:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Extensão Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [CLI do Azure](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [CLI do Azure Developer (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opcional)
  - Python 3.12 ou posterior

Execute o [guia de início rápido dos agentes alojados com `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) pelo menos uma vez antes da apresentação, para ter um projeto Foundry, uma implementação de modelo e um Azure Container Registry funcionais que possa usar como referência se algum participante tiver dificuldades.

---

## Apresentação dos diapositivos

A apresentação segue o mesmo fluxo dos laboratórios. Sugestões de tópicos a abordar em cada secção:

| Secção                     | Mensagem principal                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Título e agenda            | Apresente o workshop como uma experiência que vai do *VS Code ao Foundry* sem necessidade de alternar entre portais.                                |
| Porquê agentes alojados?          | Runtime gerido, implementação baseada em ACR e API compatível com OpenAI, `/responses` com âmbito limitado aos projetos Foundry.        |
| Diagrama da arquitetura        | Explique a arquitetura do [README](../README.md#architecture): scaffold, Inspector, ACR e Agent Service.   |
| Anatomia de um agente alojado   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - o que faz cada ficheiro.                              |
| Demonstração ao vivo: agente executivo  | Mude para o VS Code e execute a [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demonstração completa (consulte [Demonstração 1](#demo-1-executive-agent)). |
| Demonstração ao vivo: avaliador de compatibilidade entre currículo e emprego | Mude para o VS Code e execute a [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demonstração de 4 agentes (consulte [Demonstração 2](#demo-2-resume-to-job-fit-evaluator)). |
| Apresentação do Laboratório 01                | Passe a palavra aos participantes. Indique-lhes [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Padrões multiagente        | Sequencial vs. simultâneo vs. transferência - faça uma pré-visualização antes de começar o Laboratório 02.                                           |
| Apresentação do Laboratório 02                | Passe a palavra aos participantes. Indique-lhes [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Conclusão e recursos       | Ligações para continuar a aprender, na secção [Recursos adicionais](#additional-resources) .                      |

---

## Demonstrações

A apresentação inclui duas demonstrações ao vivo. Reserve 10 minutos para cada uma.

| Demonstração | Laboratório | Ficheiros | O que apresentar |
|------|-----|-------|--------------|
| Agente executivo | Laboratório 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agente alojado único; traduzir jargão técnico num resumo executivo |
| Avaliador de compatibilidade entre currículo e emprego | Laboratório 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orquestração com 4 agentes; avaliar a compatibilidade entre currículo e emprego e gerar uma recomendação |

### Demonstração 1: agente executivo

Um agente autónomo em [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Utilize-o como demonstração de 10 minutos antes do Laboratório 01.

1. Abra [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) e percorra a definição do agente (pedido de sistema, modelo e framework).
2. Prima `F5` para iniciar o **Agent Inspector** localmente.
3. Cole o pedido de exemplo do [README](../README.md#see-it-in-action) e mostre a resposta em formato de resumo executivo.
4. Mostre [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) e [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) para explicar os artefactos de implementação.
5. Demonstre o fluxo de implementação (criação da imagem Docker, envio para o ACR e criação do agente alojado) sem esperar pela conclusão.

### Demonstração 2: avaliador de compatibilidade entre currículo e emprego

Um fluxo de trabalho de 4 agentes em [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Utilize-o como demonstração de 10 minutos antes do Laboratório 02.

1. Abra [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) e mostre como os quatro agentes estão ligados numa orquestração sequencial.
2. Prima `F5` para iniciar o **Agent Inspector** para o fluxo de trabalho multiagente.
3. Cole uma descrição de emprego curta e um currículo de exemplo na conversa do Inspector.
4. Percorra o pipeline de quatro agentes: analisador de currículos, extrator de requisitos do emprego, avaliador de compatibilidade e redator de recomendações.
5. Saliente como o resultado de cada subagente se torna o contexto do agente seguinte, destacando o padrão de transferência.
6. Mostre [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) para comparar com o equivalente de agente único da Demonstração 1.

---

## Sugestões para a apresentação

- **Defina as expectativas desde o início.** Os agentes alojados estão em pré-visualização - indique desde logo as limitações regionais e as quotas, para evitar surpresas aos participantes a meio do laboratório.
- **Execute primeiro a tarefa de pré-requisitos.** Ambos os laboratórios incluem uma tarefa do `Validate prerequisites` VS Code - peça aos participantes que a executem antes de escreverem qualquer código.
- **Mantenha o Agent Inspector visível.** A maioria dos momentos de revelação acontece quando os participantes veem a `/responses` comunicação de ida e volta local em ação.
- **Tenha um projeto de reserva.** Se o projeto Foundry de algum participante atingir o limite de quota, partilhe um projeto previamente aprovisionado para a etapa de implementação, em vez de bloquear o grupo.
- **Organize os participantes em pares.** O Laboratório 02 (multiagente) é significativamente mais fácil quando os participantes podem discutir a orquestração com um colega.
- **Utilize os módulos da documentação como pontos de controlo.** A pasta `docs/` de cada laboratório está dividida em módulos numerados - utilize-os como pausas naturais.
- **Pré-carregue a imagem Docker base** nos computadores partilhados do laboratório para evitar limites de frequência do registo.

---

## Resolução de problemas durante a apresentação

| Sintoma                                      | Primeira tentativa                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| O Agent Inspector não consegue estabelecer ligação               | Confirme se a porta `8088` está livre e se a tarefa `Run Agent HTTP Server` está em execução.               |
| O depurador não consegue anexar-se                     | Verifique se a porta `5679` está livre; reinicie o VS Code se `debugpy` já estiver em utilização.                           |
| `azd up` falha com um erro de autenticação               | Execute `az login` e `azd auth login`, e certifique-se de que está selecionado o inquilino correto.                              |
| A implementação fica bloqueada durante o envio para o ACR                 | Verifique se o Docker Desktop está em execução e se o utilizador tem `AcrPush` permissões no registo.                              |
| O modelo devolve 404 / implementação não encontrada     | O nome da implementação do modelo em `agent.yaml` tem de corresponder à implementação no projeto Foundry.              |
| O agente alojado fica bloqueado em `Provisioning`         | Verifique se a região do projeto [suporta agentes alojados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) e se existe quota disponível. |
| O playground devolve 401                       | Volte a autenticar a extensão Foundry na barra de atividades do VS Code.                                     |

Para obter orientações mais detalhadas, cada laboratório inclui o seu próprio `08-troubleshooting.md` documento - encaminhe os participantes para lá:

- Laboratório 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratório 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personalizar esta sessão

Pode adaptar o workshop ao seu público. Algumas variações comuns:

- **Público com experiência de back-end:** dedique mais tempo a `agent.yaml`, Docker e ACR; reduza a demonstração do playground.
- **Público de programadores não profissionais:** permaneça na interface da extensão Foundry para criar o scaffold; reduza os passos da CLI.
- **Sessão de 60 minutos num único percurso:** apresente apenas a introdução, a demonstração e o Laboratório 01.
- **Apenas para o workshop (sem diapositivos) formato:** abra ambos os READMEs dos laboratórios e use-os como guião principal.

Se ampliar os laboratórios, contribua com as alterações através de um PR para que outros formadores também beneficiem.

---

## Recursos adicionais

- [Documentação do Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Descrição geral dos agentes alojados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Início rápido: implemente o seu primeiro agente alojado (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Implementar um agente alojado (guia prático)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contactos

Se tiver dúvidas sobre a realização desta sessão, abra uma questão no [repositório do workshop](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) e mencione o responsável.

| Função                | Nome           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Responsável / contacto| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido utilizando o serviço de tradução automática [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, esteja ciente de que traduções automáticas podem conter erros ou imprecisões. O documento original na sua língua nativa deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas resultantes da utilização desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->