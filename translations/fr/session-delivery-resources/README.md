# Comment animer cette session

Merci d’animer cette session!

Avant d’animer l’atelier, veuillez :

1. Lire intégralement ce document et toutes les ressources incluses.
2. Regarder l’enregistrement de l’animation de la session et la présentation complète de l’atelier.
3. Effectuer les deux ateliers pratiques de bout en bout sur votre propre machine **au moins une fois** avant l’événement.
4. Valider votre projet Microsoft Foundry, vos déploiements de modèles et vos quotas.
5. Contacter la personne responsable de la maintenance si quelque chose n’est pas clair.

---

## Résumé des fichiers

| Ressource                      | Lien                                                                             | Description                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Diaporama de l’atelier           | [Diaporama de l’atelier](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Diapositives de présentation de cet atelier, avec les notes de présentation et des vidéos de démonstration intégrées        |
| Enregistrement de l’animation de la session    | _À fournir par la personne responsable de la maintenance_                                               | Enregistrement de l’introduction de l’atelier et de la présentation des diapositives                                              |
| Enregistrement complet de l’atelier | _À fournir par la personne responsable de la maintenance_                                               | Enregistrement complet des deux ateliers pratiques, du point de vue d’un participant                              |
| Documentation de l’atelier        | [Dépôt](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Dépôt source, fichiers README des ateliers pratiques et modules pas à pas                                       |
| Atelier pratique 01 - agent unique         | [Atelier pratique 01](../workshop/lab01-single-agent/README.md)                               | Atelier pratique : créer, tester et déployer l’agent *Explain Like I'm an Executive* hébergé     |
| Atelier pratique 02 - workflow multi-agent | [Atelier pratique 02](../workshop/lab02-multi-agent/README.md)                                | Atelier pratique : créer le workflow à 4 agents *Resume to Job Fit Evaluator* workflow                     |
| Démo 1 : agent exécutif             | [agent de Lab01](../../../workshop/lab01-single-agent/agent)                                              | Démo de l’atelier pratique 01 : traduire le jargon technique en résumé destiné aux cadres                          |
| Démo 2 : Resume to Job Fit Evaluator | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Démo de l’atelier pratique 02 : workflow à 4 agents qui évalue l’adéquation entre un CV et un emploi et génère des recommandations     |

> **Remarque à l’attention des formateurs:** Les liens vers le diaporama et les vidéos seront ajoutés une fois les enregistrements publiés. En attendant, contactez la personne responsable de la maintenance (consultez [Contacts](#contacts)) pour obtenir les ressources les plus récentes.

---

## Pour commencer

Cet atelier apprend aux développeurs à créer, tester et déployer des agents d’IA dans **Microsoft Foundry Agent Service** en tant qu’ **agents hébergés** entièrement depuis VS Code, à l’aide de l’extension **Microsoft Foundry Toolkit** .

L’atelier est divisé en plusieurs sections comprenant des diapositives, **2 démonstrations en direct**, et **2 ateliers pratiques**.

### Durée

#### Présentation complète (environ 2 heures)

| Durée            | Description                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Introduction : agents hébergés, Foundry Agent Service et la boîte à outils         |
| 10:00 - 20:00   | Démo : agent exécutif de bout en bout                                     |
| 20:00 - 60:00   | Atelier pratique 01 - agent unique (création, tests locaux, déploiement, environnement de test)     |
| 60:00 - 110:00  | Atelier pratique 02 - workflow multi-agent (Resume to Job Fit Evaluator)         |
| 110:00 - 120:00 | Conclusion, questions-réponses et ressources pour poursuivre l’apprentissage                       |

#### Présentation courte (environ 75 minutes)

| Durée          | Description                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Introduction et aperçu                                           |
| 10:00 - 20:00 | Démo : agent exécutif                                        |
| 20:00 - 70:00 | Atelier pratique 01 uniquement (invitez les participants à réaliser l’atelier pratique 02 à leur rythme)        |
| 70:00 - 75:00 | Conclusion et questions-réponses                                              |

### Préparation

| Ressource                       | Lien                                                                                          | Description                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Documentation de l’atelier         | [Dépôt](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Documentation et code source de l’atelier                 |
| Instructions pour l’atelier pratique 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Atelier pratique : agent hébergé unique                 |
| Instructions pour l’atelier pratique 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Atelier pratique : workflow multi-agent                |
| Liste de vérification des prérequis        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Outils, comptes et accès Azure nécessaires        |
| Guide de démarrage rapide des agents hébergés (azd) | [Découvrir](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Guide de démarrage rapide officiel pour déployer un agent hébergé avec `azd` |
| Disponibilité régionale des agents hébergés | [Découvrir](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Régions prises en charge pour les agents hébergés (préversion)     |

### Prérequis pour les formateurs

Avant l’animation, assurez-vous de disposer des éléments suivants :

- Un **abonnement Azure** avec l’autorisation de créer des ressources (Rôle Propriétaire ou Contributeur sur un groupe de ressources).
- Accès à un **projet Microsoft Foundry** dans une [région qui prend en charge les agents hébergés](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Quota pour **gpt-4.1** (ou **gpt-4.1-mini**) dans votre projet Foundry.
- Les outils suivants installés :
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Extension Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Facultatif)
  - Python 3.12 ou ultérieur

Exécutez le [guide de démarrage rapide des agents hébergés avec `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) au moins une fois avant l’animation, afin de disposer d’un projet Foundry validé, d’un déploiement de modèle et d’un registre Azure Container Registry à utiliser comme référence si un participant rencontre un problème.

---

## Présentation des diapositives

Le diaporama suit le même déroulement que les ateliers pratiques. Voici des suggestions de points à aborder pour chaque section :

| Section                     | Message clé                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Titre et ordre du jour            | Présentez l’atelier comme un parcours de *VS Code vers Foundry* sans avoir à basculer vers le portail.                                |
| Pourquoi des agents hébergés ?          | Environnement d’exécution géré, déploiement basé sur ACR, API compatible avec OpenAI, `/responses` limité aux projets Foundry.        |
| Schéma d’architecture        | Présentez l’architecture du [README](../README.md#architecture): squelette, Inspector, ACR, Agent Service.   |
| Anatomie d’un agent hébergé   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` : rôle de chaque fichier.                              |
| Démo en direct : agent exécutif  | Passez à VS Code et exécutez la [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) démo de bout en bout (voir [Démo 1](#demo-1-executive-agent)). |
| Démo en direct : Resume to Job Fit Evaluator | Passez à VS Code et exécutez la [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) démo à 4 agents (voir [Démo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Présentation de l’atelier pratique 01                | Lancez les participants. Indiquez-leur [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| les modèles multi-agents        | Séquentiel, concurrent ou avec transfert : présentez-les avant le début de l’atelier pratique 02.                                           |
| Présentation de l’atelier pratique 02                | Lancez les participants. Indiquez-leur [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Conclusion et ressources       | Liens pour poursuivre l’apprentissage dans la section [Ressources supplémentaires](#additional-resources) .                      |

---

## Démonstrations

Deux démonstrations en direct sont incluses dans la présentation. Prévoyez 10 minutes pour chacune.

| Démo | Atelier pratique | Fichiers | Éléments à présenter |
|------|-----|-------|--------------|
| Agent exécutif | Atelier pratique 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Agent hébergé unique ; traduire le jargon technique en résumé destiné aux cadres |
| Resume to Job Fit Evaluator | Atelier pratique 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orchestration à 4 agents ; évaluer l’adéquation entre un CV et un emploi et générer une recommandation |

### Démo 1 : agent exécutif

Un agent autonome dans [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Utilisez-le pour une démo de 10 minutes avant l’atelier pratique 01.

1. Ouvrez [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) et présentez la définition de l’agent (invite système, modèle, framework).
2. Appuyez sur `F5` pour lancer **Agent Inspector** en local.
3. Collez l’invite d’exemple du [README](../README.md#see-it-in-action) et montrez la réponse sous forme de résumé destiné aux cadres.
4. Montrez [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) et [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) pour expliquer les artefacts de déploiement.
5. Faites une démonstration du flux de déploiement (création de l’image Docker, envoi vers ACR, création de l’agent hébergé) sans attendre la fin du processus.

### Démo 2 : Resume to Job Fit Evaluator

Un workflow à 4 agents dans [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Utilisez-le pour une démo de 10 minutes avant l’atelier pratique 02.

1. Ouvrez [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) et montrez comment les quatre agents sont reliés dans une orchestration séquentielle.
2. Appuyez sur `F5` pour lancer **Agent Inspector** pour le workflow multi-agent.
3. Collez une courte description de poste et un CV d’exemple dans le chat d’Inspector.
4. Présentez le pipeline des quatre agents : analyseur de CV, extracteur des exigences du poste, évaluateur de l’adéquation et rédacteur de recommandations.
5. Soulignez comment la sortie de chaque sous-agent devient le contexte de l’agent suivant, afin de mettre en évidence le modèle de transfert.
6. Montrez [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) pour comparer avec l’équivalent à agent unique de la démo 1.

---

## Conseils pour l’animation

- **Définissez les attentes dès le début.** Les agents hébergés sont en préversion : signalez d’emblée les restrictions régionales et les quotas pour éviter les mauvaises surprises en plein atelier.
- **Exécutez d’abord la tâche de vérification des prérequis.** Les deux ateliers pratiques comprennent une tâche `Validate prerequisites` VS Code : demandez aux participants de l’exécuter avant d’écrire du code.
- **Gardez Agent Inspector à l’écran.** La plupart des moments « eurêka » surviennent lorsque les participants voient s’animer l’aller-retour local `/responses` .
- **Prévoyez un projet de secours.** Si le quota du projet Foundry d’un participant est insuffisant, fournissez un projet préconfiguré pour l’étape de déploiement plutôt que de bloquer tout le groupe.
- **Faites travailler les participants en binômes.** L’atelier pratique 02 (multi-agent) est nettement plus facile lorsque les participants peuvent discuter de l’orchestration avec un partenaire.
- **Utilisez les modules de documentation comme points de contrôle.** Le dossier `docs/` de chaque atelier pratique est divisé en modules numérotés : utilisez-les comme pauses naturelles.
- **Téléchargez à l’avance l’image Docker de base** sur les machines partagées de l’atelier pour éviter les limitations de débit du registre.

---

## Dépannage pendant l’animation

| Symptôme                                      | Première chose à essayer                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector ne peut pas se connecter               | Vérifiez que le port `8088` est libre et que la tâche `Run Agent HTTP Server` est en cours d’exécution.               |
| Échec de l’attachement du débogueur                     | Vérifiez que le port `5679` est libre ; redémarrez VS Code si le port `debugpy` est déjà utilisé.                           |
| `azd up` échoue avec une erreur d’authentification               | Exécutez `az login` et `azd auth login`, puis vérifiez que le bon locataire est sélectionné.                              |
| Le déploiement reste bloqué lors de l’envoi vers ACR                 | Vérifiez que Docker Desktop est en cours d’exécution et que l’utilisateur dispose des droits `AcrPush` sur le registre.                              |
| Le modèle renvoie une erreur 404 / deployment-not-found     | Le nom du déploiement du modèle dans `agent.yaml` doit correspondre au déploiement dans le projet Foundry.              |
| L’agent hébergé reste bloqué dans `Provisioning`         | Vérifiez que la région du projet [prend en charge les agents hébergés](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) et que le quota est disponible. |
| L’environnement de test renvoie une erreur 401                       | Réauthentifiez l’extension Foundry depuis la barre d’activité de VS Code.                                     |

Pour obtenir des conseils plus détaillés, chaque atelier pratique comprend son propre `08-troubleshooting.md` document : orientez les participants vers celui-ci :

- Atelier pratique 01 : [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Atelier pratique 02 : [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Personnaliser cette session

Vous pouvez adapter l’atelier à votre public. Voici quelques variantes courantes :

- **Public technique:** consacrez plus de temps à `agent.yaml`, Docker et ACR ; raccourcissez la démonstration dans l’environnement de test.
- **Public de développeurs citoyens:** restez dans l’interface de l’extension Foundry pour le squelette ; réduisez les étapes de CLI.
- **Créneau de 60 minutes sur un seul sujet:** présentez l’introduction, la démo et l’atelier pratique 01 uniquement.
- **Réservé aux ateliers (sans diapositives) format:** ouvrez les fichiers README des deux ateliers et utilisez-les comme script principal.

Si vous prolongez les ateliers, veuillez contribuer aux modifications en envoyant une PR afin que les autres formateurs puissent en bénéficier.

---

## Ressources supplémentaires

- [Documentation Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Présentation des agents hébergés](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Démarrage rapide : déployer votre premier agent hébergé (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Déployer un agent hébergé (guide pratique)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Contacts

Si vous avez des questions sur l’animation de cette session, veuillez ouvrir un ticket dans le [dépôt de l’atelier](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) et mentionner le responsable de la maintenance.

| Rôle                | Nom           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Responsable de la maintenance / contact| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->