# Como conduzir esta sessão

Agradecemos por conduzir esta sessão!

Antes de conduzir o workshop, faça o seguinte:

1. Leia este documento e todos os recursos incluídos na íntegra.
2. Assista à gravação da condução da sessão e à demonstração completa do workshop.
3. Faça os dois laboratórios práticos do início ao fim em sua própria máquina **pelo menos uma vez** antes do evento.
4. Valide seu projeto do Microsoft Foundry, as implantações de modelos e as cotas.
5. Entre em contato com a pessoa responsável pela manutenção se algo não estiver claro.

---

## Resumo dos arquivos

| Recurso                      | Link                                                                             | Descrição                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Apresentação de slides do workshop           | [Apresentação do workshop](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Slides da apresentação deste workshop, com notas do apresentador e vídeos de demonstração incorporados        |
| Gravação da condução da sessão    | _A ser fornecida pela pessoa responsável pela manutenção_                                               | Gravação da introdução ao workshop e da apresentação dos slides                                              |
| Gravação completa do workshop | _A ser fornecida pela pessoa responsável pela manutenção_                                               | Gravação completa dos dois laboratórios, na perspectiva de quem está aprendendo                              |
| Documentação do workshop        | [Repositório](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repositório de origem, READMEs dos laboratórios e módulos passo a passo                                       |
| Laboratório 01 - agente único         | [Laboratório 01](../workshop/lab01-single-agent/README.md)                               | Laboratório prático: crie, teste e implante o *Explique como se eu fosse um executivo* agente hospedado     |
| Laboratório 02 - fluxo de trabalho multiagente | [Laboratório 02](../workshop/lab02-multi-agent/README.md)                                | Laboratório prático: crie o fluxo de trabalho com 4 agentes *Avaliador de compatibilidade entre currículo e vaga* fluxo de trabalho                     |
| Demonstração 1: Agente executivo             | [agente do Lab01](../../../workshop/lab01-single-agent/agent)                                              | Demonstração do Lab 01: transforme jargões técnicos em um resumo executivo                          |
| Demonstração 2: Avaliador de compatibilidade entre currículo e vaga | [Copiloto de carreira pessoal](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demonstração do Lab 02: fluxo de trabalho com 4 agentes que avalia a compatibilidade entre currículo e vaga e gera recomendações     |

> **Observação para instrutores:** Os links para os slides e vídeos serão adicionados quando as gravações forem publicadas. Até lá, entre em contato com a pessoa responsável pela manutenção (consulte [Contatos](#contacts)) para obter os materiais mais recentes.

---

## Primeiros passos

Este workshop ensina desenvolvedores a criar, testar e implantar agentes de IA no **Microsoft Foundry Agent Service** como **Agentes hospedados** inteiramente no VS Code, usando a extensão **Microsoft Foundry Toolkit** .

O workshop está dividido em várias seções, incluindo slides, **2 demonstrações ao vivo**, e **2 laboratórios práticos**.

### Cronograma

#### Apresentação completa (cerca de 2 horas)

| Horário            | Descrição                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introdução: agentes hospedados, Foundry Agent Service e o kit de ferramentas         |
| 10:00 - 20:00   | Demonstração: Agente executivo do início ao fim                                     |
| 20:00 - 60:00   | Lab 01 - agente único (criação, teste local, implantação e playground)     |
| 60:00 - 110:00  | Lab 02 - fluxo de trabalho multiagente (Avaliador de compatibilidade entre currículo e vaga)         |
| 110:00 - 120:00 | Encerramento, perguntas e respostas e recursos para continuar aprendendo                       |

#### Apresentação resumida (cerca de 75 minutos)

| Horário          | Descrição                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introdução e visão geral                                           |
| 10:00 - 20:00 | Demonstração: Agente executivo                                        |
| 20:00 - 70:00 | Somente Lab 01 (indique aos participantes o Lab 02 para fazerem no próprio ritmo)        |
| 70:00 - 75:00 | Encerramento e perguntas e respostas                                              |

### Preparação

| Recurso                       | Link                                                                                          | Descrição                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentação do workshop         | [Repositório](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentação e código-fonte do workshop                 |
| Instruções do Lab 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laboratório prático: agente hospedado único                 |
| Instruções do Lab 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laboratório prático: fluxo de trabalho multiagente                |
| Lista de verificação de pré-requisitos        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Ferramentas, contas e acesso ao Azure necessários        |
| Início rápido dos agentes hospedados (azd) | [Saiba mais](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Início rápido oficial para implantar um agente hospedado com `azd` |
| Disponibilidade regional dos agentes hospedados | [Saiba mais](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Regiões com suporte para agentes hospedados (versão prévia)     |

### Pré-requisitos para instrutores

Antes de conduzir o workshop, verifique se você tem:

- Uma **assinatura do Azure** com permissão para criar recursos (A função de Proprietário ou Colaborador em um grupo de recursos).
- Acesso a um **projeto do Microsoft Foundry** em uma [região com suporte para agentes hospedados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Cota para **gpt-4.1** (ou **gpt-4.1-mini**) no seu projeto do Foundry.
- As seguintes ferramentas instaladas:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Extensão Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [CLI do Azure](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opcional)
  - Python 3.12 ou posterior

Execute o [início rápido dos agentes hospedados com `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) pelo menos uma vez antes da apresentação, para ter como referência um projeto do Foundry validado, uma implantação de modelo e um Registro de Contêiner do Azure caso alguém tenha dificuldades.

---

## Apresentação dos slides

A apresentação segue o mesmo fluxo dos laboratórios. Sugestões de tópicos para cada seção:

| Seção                     | Mensagem principal                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Título e agenda            | Apresente o workshop como uma jornada do *VS Code ao Foundry* sem precisar alternar para o portal.                                |
| Por que agentes hospedados?          | Runtime gerenciado, implantação baseada no ACR e API compatível com OpenAI, `/responses` com escopo limitado aos projetos do Foundry.        |
| Diagrama de arquitetura        | Apresente a [arquitetura do README](../README.md#architecture): scaffold, Inspector, ACR, Agent Service.   |
| Anatomia de um agente hospedado   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - o que cada arquivo faz.                              |
| Demonstração ao vivo: Agente executivo  | Alterne para o VS Code e execute a [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demonstração do início ao fim (consulte [Demonstração 1](#demo-1-executive-agent)). |
| Demonstração ao vivo: Avaliador de compatibilidade entre currículo e vaga | Alterne para o VS Code e execute a [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demonstração com 4 agentes (consulte [Demonstração 2](#demo-2-resume-to-job-fit-evaluator)). |
| Visão geral do Lab 01                | Deixe os participantes continuarem. Indique [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Padrões multiagente        | Sequencial versus concorrente versus transferência - apresente uma prévia antes de começar o Lab 02.                                           |
| Visão geral do Lab 02                | Deixe os participantes continuarem. Indique [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Encerramento e recursos       | Links para continuar aprendendo na seção [Recursos adicionais](#additional-resources) .                      |

---

## Demonstrações

A apresentação inclui duas demonstrações ao vivo. Reserve 10 minutos para cada uma.

| Demonstração | Laboratório | Arquivos | O que mostrar |
|------|-----|-------|--------------|
| Agente executivo | Lab 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agente hospedado único; transforme jargões técnicos em um resumo executivo |
| Avaliador de compatibilidade entre currículo e vaga | Lab 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orquestração com 4 agentes; avalie a compatibilidade entre currículo e vaga e gere uma recomendação |

### Demonstração 1: Agente executivo

Um agente independente em [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Use-o como demonstração de 10 minutos antes do Lab 01.

1. Abra [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) e examine a definição do agente (prompt do sistema, modelo, framework).
2. Pressione `F5` para iniciar o **Agent Inspector** localmente.
3. Cole o prompt de exemplo do [README](../README.md#see-it-in-action) e mostre a resposta em formato de resumo executivo.
4. Mostre [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) e [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) para explicar os artefatos de implantação.
5. Demonstre o fluxo de implantação (compilação do Docker, envio para o ACR e criação do agente hospedado) sem esperar a conclusão.

### Demonstração 2: Avaliador de compatibilidade entre currículo e vaga

Um fluxo de trabalho com 4 agentes em [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Use-o como demonstração de 10 minutos antes do Lab 02.

1. Abra [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) e mostre como os quatro agentes são conectados em uma orquestração sequencial.
2. Pressione `F5` para iniciar o **Agent Inspector** para o fluxo de trabalho multiagente.
3. Cole uma descrição curta de vaga e um currículo de exemplo no chat do Inspector.
4. Apresente o pipeline com quatro agentes: analisador de currículos, extrator de requisitos da vaga, avaliador de compatibilidade e redator de recomendações.
5. Destaque como a saída de cada subagente se torna o contexto do agente seguinte, enfatizando o padrão de transferência.
6. Mostre [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) para comparar com o equivalente de agente único da Demonstração 1.

---

## Dicas para conduzir a sessão

- **Alinhe as expectativas desde o início.** Os agentes hospedados estão em versão prévia - destaque desde o início as limitações regionais e de cota para evitar surpresas durante o laboratório.
- **Execute primeiro a tarefa de pré-requisitos.** Os dois laboratórios incluem uma tarefa do `Validate prerequisites` VS Code - peça aos participantes que a executem antes de escrever qualquer código.
- **Mantenha o Agent Inspector visível.** A maioria dos momentos de descoberta acontece quando os participantes veem a ida e volta local `/responses` em ação.
- **Tenha um projeto de reserva.** Se o projeto do Foundry de alguém atingir o limite de cota, compartilhe um projeto provisionado previamente para a etapa de implantação, em vez de interromper a atividade do grupo.
- **Forme duplas entre os participantes.** O (multiagente) do Lab 02 fica significativamente mais fácil quando os participantes podem conversar sobre a orquestração com outra pessoa.
- **Use os módulos da documentação como pontos de verificação.** A pasta `docs/` de cada laboratório está dividida em módulos numerados - use-os como pausas naturais.
- **Baixe previamente a imagem base do Docker** nas máquinas compartilhadas do laboratório para evitar limites de taxa do registro.

---

## Solução de problemas durante a apresentação

| Sintoma                                      | Primeira tentativa                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| O Agent Inspector não consegue se conectar               | Confirme se a porta `8088` está livre e se a tarefa `Run Agent HTTP Server` está em execução.               |
| O depurador não consegue se conectar                     | Verifique se a porta `5679` está livre; reinicie o VS Code se `debugpy` já estiver em uso.                           |
| `azd up` falha com erro de autenticação               | Execute `az login` e `azd auth login`, e confirme se o locatário correto está selecionado.                              |
| A implantação trava durante o envio para o ACR                 | Verifique se o Docker Desktop está em execução e se o usuário tem `AcrPush` permissão no registro.                              |
| O modelo retorna 404 / deployment-not-found     | O nome da implantação do modelo em `agent.yaml` deve corresponder à implantação no projeto do Foundry.              |
| O agente hospedado fica travado em `Provisioning`         | Verifique se a região do projeto [tem suporte para agentes hospedados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) e se há cota disponível. |
| O playground retorna 401                       | Autentique novamente a extensão do Foundry na barra de atividades do VS Code.                                     |

Para obter orientações mais detalhadas, cada laboratório inclui seu próprio `08-troubleshooting.md` documento - indique-o aos participantes:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personalizar esta sessão

Fique à vontade para adaptar o workshop ao seu público. Algumas variações comuns:

- **Público de back-end:** dedique mais tempo a `agent.yaml`, Docker e ACR; reduza a demonstração do playground.
- **Público de desenvolvedores cidadãos:** permaneça na interface da extensão do Foundry para criar o scaffold; reduza as etapas da CLI.
- **Sessão de 60 minutos em trilha única:** faça apenas a introdução, a demonstração e o Lab 01.
- **Exclusivo para workshops (sem slides) formato:** abra os dois READMEs dos laboratórios e use-os como roteiro principal.

Se você ampliar os laboratórios, contribua com as alterações de volta por meio de um PR para que outros instrutores também se beneficiem.

---

## Recursos adicionais

- [Documentação do Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Visão geral dos agentes hospedados](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Início rápido: implante seu primeiro agente hospedado (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Implantar um agente hospedado (guia prático)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit para VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contatos

Se tiver dúvidas sobre como ministrar esta sessão, abra uma issue no [repositório do workshop](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) e marque o mantenedor.

| Função                | Nome           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Mantenedor / contato| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Aviso Legal**:
Este documento foi traduzido usando o serviço de tradução por IA [Co-op Translator](https://github.com/Azure/co-op-translator). Embora nos esforcemos pela precisão, por favor, esteja ciente de que traduções automatizadas podem conter erros ou imprecisões. O documento original em seu idioma nativo deve ser considerado a fonte autorizada. Para informações críticas, recomenda-se tradução profissional humana. Não nos responsabilizamos por quaisquer mal-entendidos ou interpretações incorretas decorrentes do uso desta tradução.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->