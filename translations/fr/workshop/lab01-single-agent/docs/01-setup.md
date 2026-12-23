# Configuration : extension, projet et modèle

⏱️ ~15 min

Dans ce module, vous installez et vérifiez l’extension Foundry Toolkit, créez (ou vous connectez à) un projet Foundry, puis déployez un modèle que votre agent utilisera.

## Étape 1 : Installer Foundry Toolkit

**Foundry Toolkit pour VS Code** est l’extension principale de cet atelier. Elle permet de créer des projets, de déployer des modèles, de générer la structure d’agents et de les tester localement (Agent Inspector), ainsi que de les déployer dans le cloud, le tout depuis VS Code.

1. Ouvrez VS Code, puis appuyez sur `Ctrl+Shift+X` pour ouvrir le panneau **Extensions** .
2. Recherchez **Foundry Toolkit**.
3. Installez **Foundry Toolkit pour VS Code** (Éditeur : Microsoft, ID : `ms-windows-ai-studio.windows-ai-studio`).
4. Après l’installation, l’icône **Foundry Toolkit** apparaît dans la barre d’activité (barre latérale gauche).

> *Remarque : dans les anciennes versions de l’extension, la barre d’activité peut afficher « AI TOOLKIT ». Les fonctionnalités sont identiques.*

![Icône Foundry Toolkit sélectionnée dans la barre d’activité de VS Code, la barre latérale affichant My Resources (projet avec Models, Agents, Tools, Knowledge et Evaluations) et Developer Tools](../../../../../translated_images/fr/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Étape 2 : Configurer selon votre accès

> **Choisissez votre parcours:** Développez la section ci-dessous correspondant à votre configuration. Vous n’avez besoin de suivre qu’un seul **seul** parcours.

<details>
<summary><strong>🅰️ Parcours A - Cloud Azure (nécessite un abonnement Azure)</strong></summary>

### Azure CLI

1. Installez depuis [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Vérifiez : `az --version` (version 2.80.0 ou ultérieure attendue).
3. Connectez-vous : `az login`

### Options d’authentification

Le [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) utilise [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) plusieurs méthodes d’authentification, qu’il essaie successivement. Choisissez celle qui convient à votre environnement :

#### Option 1 : Comptes VS Code (recommandée pour les ateliers)
1. Cliquez sur l’icône **Accounts** (comptes) (silhouette de personne) dans le coin inférieur gauche de VS Code.
2. Sélectionnez **Sign in to use Microsoft Foundry** (ou **Sign in with Azure**).
3. Un navigateur s’ouvre : connectez-vous avec le compte Azure qui a accès à votre abonnement.
4. Retournez dans VS Code. Le nom de votre compte devrait apparaître dans le coin inférieur gauche.

#### Option 2 : Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Option 3 : Principal de service (Entreprise/CI)
Pour les environnements verrouillés ou l’intégration continue/et les pipelines CD, définissez ces variables d’environnement dans votre `.env` fichier :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Fonctionnement de `DefaultAzureCredential` cette méthode:** Elle essaie d’abord les variables d’environnement, puis l’identité managée, la connexion à VS Code, puis Azure CLI, et utilise la première méthode qui fonctionne. Consultez la [documentation sur la chaîne d’informations d’identification](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installez : `winget install microsoft.azd` (Windows) ou consultez la [documentation d’installation](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Vérifiez : `azd version`
3. Connectez-vous : `azd auth login`

### Docker Desktop (facultatif)

Docker est nécessaire uniquement si vous souhaitez créer des conteneurs localement. L’extension Foundry gère automatiquement leur création lors du déploiement.

1. Installez depuis [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Vérifiez : `docker info`

### Abonnement Azure et contrôle d’accès basé sur les rôles

1. Connectez-vous à [portal.azure.com](https://portal.azure.com).
2. Accédez à **Subscriptions** et vérifiez qu’au moins un abonnement est **Active**.
3. Notez votre **Subscription ID** — vous en aurez besoin dans le module 01.

![Volet Subscriptions du portail Azure affichant un abonnement actif avec son Subscription ID](../../../../../translated_images/fr/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tableau des scénarios RBAC

[Agent hébergé](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) le déploiement nécessite des **autorisations sur les données** que les rôles Azure standards `Owner` et `Contributor` n’incluent pas **ces autorisations** . Utilisez le tableau ci-dessous pour déterminer les rôles nécessaires :

| Scénario | Rôles requis | Où les attribuer |
|----------|---------------|----------------------|
| Créer un projet Foundry | **Azure AI Owner** sur la ressource Foundry | Ressource Foundry dans le portail Azure |
| Déployer sur un projet existant (de nouvelles ressources) | **Azure AI Owner** + **Contributor** sur l’abonnement | Abonnement + ressource Foundry |
| Déployer sur un projet entièrement configuré | **Reader** sur le compte + **Azure AI User** sur le projet | Compte + Projet dans le portail Azure |
| Tests locaux uniquement (aucun déploiement) | **Azure AI User** sur le projet | Projet dans le portail Azure |

> **Point essentiel:** Les rôles Azure `Owner` et `Contributor` couvrent uniquement les autorisations de *gestion* des ressources ((opérations ARM)). Vous avez besoin de [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (ou d’un rôle supérieur) pour les *opérations sur les données* telles que `agents/write` celles nécessaires à la création et au déploiement d’agents.

## Se connecter à un projet Foundry ou en créer un

![Commandes Foundry Toolkit dans la palette de commandes de VS Code](../../../../../translated_images/fr/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Appuyez sur `Ctrl+Shift+P` → saisissez **Foundry Toolkit: Create Project** → sélectionnez cette commande.
2. Sélectionnez votre **abonnement Azure** dans le menu déroulant.
3. Sélectionnez ou créez un **groupe de ressources** (par exemple, `rg-hosted-agents-workshop`).
4. Sélectionnez une **région** compatible avec les agents hébergés : `East US`, `West US 2`, ou `Sweden Central`. Consultez la [disponibilité des régions](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Saisissez un nom de projet (par exemple, `workshop-agents`).
6. Attendez 2 à 5 minutes pendant le provisionnement. Une notification de progression s’affiche dans VS Code.
7. Une fois le processus terminé, votre projet apparaît dans la barre latérale de **Foundry Toolkit** sous **My Resources**.

![Barre latérale Foundry Toolkit affichant le projet sous My Resources avec ses sections Models et Agents](../../../../../translated_images/fr/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Déployer un modèle et attribuer le rôle RBAC

Votre agent hébergé a besoin d’un modèle d’IA pour générer des réponses.

#### Matrice de sélection des modèles
Selon vos besoins, vous pouvez choisir parmi différents niveaux de modèles :

| Modèle | Idéal pour | Coût | Remarques |
|-------|----------|------|-------|
| `gpt-4.1` | Réponses nuancées de grande qualité | Plus élevé | Meilleurs résultats, recommandé pour les tests finaux |
| `gpt-4.1-mini/gpt-5-mini` | Itérations rapides, coût réduit | Plus faible | Convient au développement et aux tests rapides dans le cadre de l’atelier |
| `gpt-4.1-nano` | Tâches légères | Le plus bas | Le plus économique, mais avec des réponses plus simples |

1. Appuyez sur `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (ou cliquez sur **Model Catalog** dans la barre latérale sous **Developer Tools** → **Discover**).
2. Recherchez **gpt-4.1** dans le catalogue.
3. Trouvez **OpenAI GPT-4.1-mini** (ou `gpt-5-mini` pour une meilleure qualité) et cliquez sur **Deploy**.

![Catalogue de modèles affichant les modèles gpt-4.1 disponibles pour le déploiement dans Microsoft Foundry](../../../../../translated_images/fr/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Dans la configuration du déploiement :
   - **Nom du déploiement:** Conservez le nom par défaut ou saisissez un nom personnalisé. **Notez ce nom.**
   - **Cible:** Sélectionnez **Deploy to Foundry Toolkit** → choisissez votre projet.
5. Cliquez sur **Deploy** et attendez 1 à 3 minutes.

> **Recommandation:** Utilisez `gpt-4.1-mini/gpt-5-mini` pour l’atelier : rapide, abordable et offrant de bons résultats.

### Notez vos valeurs

Après le déploiement, notez ces deux valeurs (vous en aurez besoin dans le module 03):

| Valeur | Où la trouver |
|-------|-----------------|
| **Point de terminaison du projet** | Cliquez sur votre projet dans la barre latérale → la vue détaillée affiche l’URL (par exemple, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nom du déploiement du modèle** | Développez le projet → **Models** → le nom associé au modèle déployé (par exemple, `gpt-4.1-mini/gpt-5-mini`) |

### Attribuer le rôle RBAC

> ⚠️ **C’est l’étape la plus souvent oubliée.** Sans le rôle approprié, le déploiement du module 05 échouera.

#### De quel rôle ai-je besoin ?
Selon votre scénario, vous avez besoin des combinaisons de rôles suivantes :

| Scénario | Rôles requis | Où les attribuer |
|----------|---------------|----------------------|
| Créer un projet Foundry | **Azure AI Owner** sur la ressource Foundry | Ressource Foundry dans le portail Azure |
| Déployer sur un projet existant (de nouvelles ressources) | **Azure AI Owner** + **Contributor** sur l’abonnement | Abonnement + ressource Foundry |
| Déployer sur un projet entièrement configuré | **Reader** sur le compte + **Azure AI User** sur le projet | Compte + Projet dans le portail Azure |

**Point essentiel:** Les rôles Azure `Owner` et `Contributor` couvrent uniquement les autorisations de *gestion* des ressources. Vous avez besoin de **Azure AI User** (ou d’un rôle supérieur) pour les *opérations sur les données* telles que celles `agents/write` nécessaires à la création et au déploiement d’agents.

1. Ouvrez [portal.azure.com](https://portal.azure.com).
2. Recherchez le nom de votre **projet Foundry** → cliquez sur le résultat de type **"Foundry Toolkit project"** (et NON sur le compte parent).
3. Cliquez sur **Access control (IAM)** dans le volet de navigation de gauche.
4. Cliquez sur **+ Add** → **Add role assignment**.
5. **Onglet Role:** Recherchez **Azure AI User**, sélectionnez-le, puis cliquez sur **Next**.
6. **Onglet Members:** Sélectionnez **User, group, or service principal** → cliquez sur **+ Select members** → recherchez et sélectionnez votre compte → cliquez sur **Select**.
7. Cliquez sur **Review + assign** → **Review + assign** à nouveau.
8. **Attendez 1 à 2 minutes** pour la propagation des autorisations.

> **Pourquoi ce rôle ??** Les rôles Azure `Owner`/`Contributor` accordent uniquement des autorisations de gestion. Le rôle **Azure AI User** accorde les autorisations sur les `agents/write` données nécessaires à la création et au déploiement d’agents. Consultez la [documentation RBAC de Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Page Access Control IAM du portail Azure affichant l’attribution du rôle Azure AI User](../../../../../translated_images/fr/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Parcours B - Local / niveau gratuit (aucun abonnement Azure requis)</strong></summary>

### Foundry Local

Foundry Local vous permet d’exécuter des modèles d’IA sur votre propre ordinateur, sans compte cloud. Vous pouvez accéder aux modèles Foundry Local depuis Foundry Toolkit, à l’aide du catalogue de modèles, comme suit :

1. Ouvrez l’extension Foundry Toolkit.
2. Dans la navigation de Foundry Toolkit, accédez à **Developer Tools** > et sélectionnez **Model Catalog**
3. Dans la nouvelle fenêtre, sélectionnez **local** dans la barre de navigation. 
4. Faites défiler jusqu’à **Phi 4 Mini,** et cliquez sur le **bouton d’ajout** une fenêtre contextuelle indiquera que le téléchargement du modèle est en cours.
5. Une fois le téléchargement du modèle terminé, vous pouvez passer à l’étape suivante.

</details>

### ✅ Point de contrôle


- [ ] `Ctrl+Shift+P` → « Foundry Toolkit » affiche les commandes disponibles
- [ ] L’extension Foundry Toolkit est installée et la barre latérale se charge sans erreur
- [ ] VS Code s’ouvre et fonctionne correctement
- [ ] `python --version` affiche la version 3.12 ou ultérieure
- [ ] L’icône Foundry Toolkit est visible dans la barre d’activité de VS Code
- [ ] **Parcours A:** `az login` réussit, l’abonnement est Active
- [ ] **Parcours B:** Foundry Local est en cours d’exécution (`foundry local status`)
- [ ] **Parcours A:** Le projet Foundry est visible dans la barre latérale, le modèle est déployé et le rôle Azure AI User est attribué
- [ ] **Parcours B:** Foundry Local est en cours d’exécution avec un modèle
- [ ] Vous avez noté votre **point de terminaison** et le **nom du déploiement du modèle**



**Précédent:** [00 - Prérequis](00-prerequisites.md) · **Suivant:** [02 - Créer un agent hébergé →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->