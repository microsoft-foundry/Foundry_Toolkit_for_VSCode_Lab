# Module 6 - Déployer dans Foundry Agent Service

⏱️ ~10 min

Dans ce module, vous déployez votre workflow multi-agent testé localement dans [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) en tant qu’ **agent hébergé**. Le processus de déploiement crée une image de conteneur Docker, la pousse vers [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro), et crée une version d’agent hébergé dans [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Différence clé par rapport au labo 01:** Le processus de déploiement est identique. Foundry traite votre workflow multi-agent comme un seul agent hébergé : la complexité se trouve dans le conteneur, mais la surface de déploiement reste la même `/responses` point de terminaison.

### Pipeline de déploiement

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Vérification des prérequis

Avant le déploiement, vérifiez chacun des éléments ci-dessous :

1. **L’agent réussit les tests de fumée locaux:**
   - Vous avez effectué les deux tests de fumée du [module 5](05-test-locally.md) et le workflow a produit un résultat complet avec des cartes d’écart et des URL Microsoft Learn.

2. **Vous avez le rôle [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) ;** (pour effectuer le déploiement, vous devez au minimum disposer du rôle **Foundry Project Manager** au niveau du projet):

   > **Remarque:** Les rôles RBAC Foundry ont été renommés récemment : **Foundry User**, **Foundry Owner**, et **Foundry Project Manager** s’appelaient auparavant Azure AI User, Azure AI Owner et Azure AI Project Manager. Les ID de rôle et les autorisations n’ont pas changé.

   - Vérifiez dans [Azure Portal](https://portal.azure.com) → votre ressource de **projet** Foundry → **Contrôle d’accès (IAM)** → **Attributions de rôles** → confirmez que le rôle **Foundry User** (ou un rôle supérieur) est attribué à votre compte.

3. **Vous êtes connecté à Azure dans VS Code:**
   - Vérifiez l’icône Comptes dans le coin inférieur gauche de VS Code. Le nom de votre compte doit être visible.

4. **`agent.yaml` a les bonnes valeurs:**
   - Ouvrez `PersonalCareerCopilot/agent.yaml` et vérifiez :
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` est **pas** répertorié ici : Foundry l’injecte à l’exécution. Seul `AZURE_AI_MODEL_DEPLOYMENT_NAME` doit être déclaré.

5. **`requirements.txt` a les bonnes versions:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Étape 1 : Lancer le déploiement

### Option A : Déployer depuis Agent Inspector (recommandée)

Si l’agent s’exécute avec F5 et que Agent Inspector est ouvert :

1. Regardez dans le **coin supérieur droit** du panneau Agent Inspector.
2. Cliquez sur le bouton **Déployer** (icône de nuage avec une flèche vers le haut ↑) (L’assistant de déploiement s’ouvre.).
3. L’assistant de déploiement s’ouvre.

![Coin supérieur droit d’Agent Inspector affichant le bouton Déployer (icône de nuage)](../../../../../translated_images/fr/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Option B : Déployer depuis la palette de commandes

1. Appuyez sur `Ctrl+Shift+P` pour ouvrir la **palette de commandes**.
2. Saisissez : **Foundry Toolkit: Deploy Hosted Agent** et sélectionnez cette commande.
3. L’assistant de déploiement s’ouvre.

---

## Étape 2 : Configurer le déploiement

### 2.1 Sélectionner le projet cible

1. Une liste déroulante affiche vos projets Foundry.
2. Sélectionnez le projet utilisé tout au long de l’atelier (par exemple, `workshop-agents`).

### 2.2 Sélectionner le fichier d’agent conteneurisé

1. Vous serez invité à sélectionner le point d’entrée de l’agent.
2. Accédez à `workshop/lab02-multi-agent/PersonalCareerCopilot/` et choisissez **`main.py`**.

### 2.3 Configurer les ressources

| Paramètre | Valeur recommandée | Remarques |
|---------|------------------|-------|
| **Méthode de déploiement** | **Conteneur** (recommandé) ou **Code** | Le mode Conteneur crée une image Docker ; le mode Code téléverse les sources sous forme de fichier ZIP (aperçu) |
| **Registre de conteneurs** | **ACR par défaut** | Foundry en crée un et le gère pour vous |
| **CPU** | `0.5` | Par défaut. Les workflows multi-agents n’ont pas besoin de davantage de CPU, car les appels aux modèles sont liés aux E//S |
| **Mémoire** | `1.0Gi` | Par défaut. Augmentez cette valeur si vous ajoutez des outils de traitement de grandes quantités de données |

---

## Étape 3 : Confirmer et déployer

1. L’assistant affiche un résumé du déploiement.
2. Vérifiez-le, puis cliquez sur **Confirmer et déployer**.
3. Suivez la progression dans VS Code.

### Ce qui se passe pendant le déploiement

Dans le panneau **Sortie** de VS Code (sélectionnez la liste déroulante « Microsoft Foundry »):

1. **Création de l’image Docker** - Crée le conteneur à partir de votre `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Envoi de l’image Docker** - Pousse l’image vers ACR (1 à 3 minutes lors du premier déploiement).

3. **Enregistrement de l’agent** - Foundry crée un agent hébergé à l’aide des `agent.yaml` métadonnées. Le nom de l’agent est `PersonalCareerCopilot`.

4. **Démarrage du conteneur** - Le conteneur démarre dans l’infrastructure gérée par Foundry avec une identité gérée par le système.

> **Le premier déploiement est plus lent** (L’envoi Docker inclut toutes les couches). Les déploiements suivants réutilisent les couches mises en cache et sont plus rapides.

### Remarques spécifiques aux agents multi-agents

- **Les quatre agents se trouvent dans un seul conteneur.** Foundry voit un seul agent hébergé. Le graphe WorkflowBuilder s’exécute en interne.
- **Les appels MCP sortent du conteneur.** Le conteneur a besoin d’un accès Internet pour communiquer avec `https://learn.microsoft.com/api/mcp`. L’infrastructure gérée par Foundry le fournit par défaut.
- **[Identité managée](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry crée automatiquement une **identité Entra dédiée pour chaque agent** lors du déploiement de chaque agent hébergé. Dans l’environnement hébergé, `DefaultAzureCredential` se résout automatiquement en cette identité d’agent : aucune configuration manuelle d’identité managée n’est nécessaire.

---

## Étape 4 : Vérifier l’état du déploiement

1. Ouvrez la barre latérale **Foundry Toolkit** (cliquez sur l’icône Foundry Toolkit dans la barre d’activité) (cliquez sur l’icône Foundry Toolkit dans la barre d’activité).
2. Sous votre projet, dans **Mes ressources**, cliquez sur **Agents**, puis sélectionnez l’onglet **Agent hébergé** .
3. Cliquez sur **PersonalCareerCopilot** (ou sur le nom de votre agent).
4. L’aire de jeu de l’agent hébergé **s’ouvre dans l’onglet** Détails **. Vérifiez** Détails du déploiement **État** → **:**:

![Aire de jeu de l’agent hébergé ouverte dans l’onglet Détails, avec les détails du déploiement indiquant que l’agent est en cours d’exécution](../../../../../translated_images/fr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| État | Signification |
|--------|---------|
| **actif** | L’agent est en cours d’exécution et prêt à accepter des requêtes |
| **création** | Le conteneur démarre (patientez 30 à 60 secondes) |
| **échec** | Le conteneur n’a pas démarré (consultez les journaux ci-dessous) |

> **Remarque:** L’onglet **Détails** peut afficher des libellés tels que « Running » ou « Started », tandis que l’état de l’API sous-jacente utilise `active`/`creating`. Ces deux affichages indiquent le même état.

> **Le démarrage d’un système multi-agent prend plus de temps** que celui d’un agent unique, car le conteneur crée 4 instances d’agent au démarrage. `creating` Une durée pouvant aller jusqu’à 2 minutes est normale.

---

## Erreurs de déploiement courantes et correctifs

### Erreur 1 : Autorisation refusée - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Correctif:** Attribuez le rôle **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** (anciennement (Azure AI User **) au niveau du**) projet **. Consultez le** module 8 - Dépannage [pour suivre les instructions étape par étape.](08-troubleshooting.md) pour suivre les instructions étape par étape.

### Erreur 2 : Docker n’est pas en cours d’exécution

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Correctif:**
1. Démarrez Docker Desktop.
2. Attendez que le message « Docker Desktop is running » s’affiche.
3. Vérifiez : `docker info`
4. **Windows:** Vérifiez que le moteur WSL 2 est activé dans les paramètres de Docker Desktop.
5. Réessayez.

### Erreur 3 : échec de pip install pendant la création de l’image Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Correctif:** Vérifiez que `requirements.txt` correspond :
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Si la création échoue toujours, il se peut que votre réseau Docker bloque PyPI. Vérifiez `docker info` les paramètres du proxy.

### Erreur 4 : échec de l’outil MCP dans l’agent hébergé

Si Gap Analyzer cesse de produire des URL Microsoft Learn après le déploiement :

**Cause fondamentale:** La politique réseau peut bloquer le trafic HTTPS sortant du conteneur.

**Correctif:**
1. Ce problème ne survient généralement pas avec la configuration par défaut de Foundry.
2. Si cela se produit, vérifiez si le réseau virtuel du projet Foundry comporte un NSG qui bloque le trafic HTTPS sortant.
3. L’outil MCP dispose d’URL de secours intégrées ; l’agent produira donc quand même un résultat (sans URL actives).

---

### Point de contrôle

- [ ] La commande de déploiement s’est terminée sans erreur dans VS Code
- [ ] L’agent apparaît dans l’onglet **Agent hébergé** lorsque vous cliquez sur **Agents** sous votre projet dans la barre latérale Foundry Toolkit
- [ ] Le nom de l’agent est `PersonalCareerCopilot` (ou le nom que vous avez choisi)
- [ ] L’état du conteneur indique **Started** ou **Running**
- [ ] (En cas d’erreurs) Vous avez identifié l’erreur, appliqué le correctif et effectué un nouveau déploiement avec succès

---

**Précédent:** [05 - Tester localement](05-test-locally.md) · **Suivant:** [07 - Vérifier dans Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->