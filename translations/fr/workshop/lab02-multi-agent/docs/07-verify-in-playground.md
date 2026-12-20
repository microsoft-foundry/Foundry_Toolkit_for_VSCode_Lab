# Module 7 - Vérifier dans le Playground

⏱️ ~10 min

Dans ce module, vous testez votre workflow multi-agent déployé dans VS Code et le portail Foundry, et vous confirmez que l’agent se comporte comme lors des tests locaux.

---

## Pourquoi tester à nouveau après le déploiement ?

L’environnement hébergé diffère de l’environnement local sur quelques points importants :

| | Local | Hébergé |
|--|-------|--------|
| **Identité** | Votre connexion personnelle (`DefaultAzureCredential`) | Identité Entra dédiée par agent (provisionnée automatiquement lors du déploiement) |
| **Point de terminaison** | `http://localhost:8088/responses` | URL gérée par Foundry Agent Service |
| **Réseau** | Votre machine → Azure OpenAI + MCP | Réseau fédérateur Azure (latence réduite) |

Une variable d’environnement mal configurée, un problème RBAC ou un appel sortant MCP bloqué apparaîtrait ici en premier.

---

## Option A : tester dans le Playground de VS Code (recommandé en premier)

### Étape 1 : accéder à votre agent hébergé

1. Cliquez sur l’icône **Foundry Toolkit** dans la barre d’activité.
2. Sous **Mes ressources**, cliquez sur **Agents** sous votre projet, sélectionnez l’onglet **Agent hébergé** puis cliquez sur votre agent.

![Playground de l’agent hébergé ouvert sur l’onglet Details, avec Deployment Details indiquant que l’agent est Running](../../../../../translated_images/fr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Étape 2 : vérifier l’état

1. Le **Playground de l’agent hébergé** s’ouvre sur l’onglet **Details** .
2. Vérifiez que **Deployment Details** → **Status** est **actif** (VS Code peut afficher « Running » ou « Started » : les deux indiquent que l’agent est prêt).

### Étape 3 : ouvrir le Playground

1. Cliquez sur l’onglet **Playground** .
2. Une fenêtre de discussion s’ouvre dans un onglet de VS Code.

### Étape 4 : exécuter vos tests de vérification

Exécutez les trois tests de vérification ci-dessous. Le test 1 réutilise l’invite de [Module 5](05-test-locally.md). Saisissez chaque message dans la zone de saisie du Playground et appuyez sur **Envoyer** (ou sur **Entrée**).

#### Test 1 - CV complet + description de poste (flux standard)

Collez l’invite complète CV + description de poste du test 1 du Module 5 (Jane Doe + ingénieure cloud senior chez Contoso Ltd).

**Attendu:**
- Score de correspondance avec le détail du calcul (échelle de 100 points)
- Section Compétences correspondantes
- Section Compétences manquantes
- **Une fiche d’écart par compétence manquante** avec des URL Microsoft Learn
- Parcours d’apprentissage avec calendrier

#### Test 2 - Test rapide et court (entrée minimale)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Attendu:**
- Score de correspondance plus faible (< 40)
- Évaluation honnête avec parcours d’apprentissage progressif
- Plusieurs fiches d’écart (AWS, Kubernetes, Terraform, CI/CD, écart d’expérience)

#### Test 3 - Candidat avec une forte correspondance

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Attendu:**
- Score de correspondance élevé (≥ 80)
- Mettre l’accent sur la préparation à l’entretien et le perfectionnement
- Peu ou pas de fiches d’écart
- Calendrier court axé sur la préparation

### Étape 5 : comparer avec les résultats locaux

Ouvrez vos notes ou l’onglet de navigateur du Module 5 où vous avez enregistré les réponses locales. Pour chaque test :

- La réponse présente-t-elle la **même structure** (score de correspondance, fiches d’écart, parcours)?
- Respecte-t-elle le **même barème d’évaluation** (détail sur 100 points)?
- Les **URL Microsoft Learn** sont-elles toujours présentes dans les fiches d’écart ?
- Y a-t-il **une fiche d’écart par compétence manquante** (sans troncature)?

> **De légères différences de formulation sont normales** - le modèle n’est pas déterministe. Concentrez-vous sur la structure, la cohérence de la notation et l’utilisation des outils MCP.

---

## Option B : tester dans le portail Foundry

Le [portail Foundry](https://ai.azure.com) propose un Playground web pratique pour le partage avec des collègues ou des parties prenantes.

### Étape 1 : ouvrir le portail Foundry

1. Ouvrez votre navigateur et accédez à [https://ai.azure.com](https://ai.azure.com).
2. Connectez-vous avec le même compte Azure que celui utilisé tout au long de l’atelier.

### Étape 2 : accéder à votre projet

1. Sur la page d’accueil, repérez **Projets récents** dans la barre latérale gauche.
2. Cliquez sur le nom de votre projet (par exemple, `workshop-agents`).
3. Si vous ne le voyez pas, cliquez sur **Tous les projets** et recherchez-le.

### Étape 3 : trouver votre agent déployé

1. Dans le volet de navigation gauche du projet, cliquez sur **Créer** → **Agents** (ou repérez la section **Agents** dans la navigation).
2. Une liste d’agents devrait s’afficher. Trouvez votre agent déployé (par exemple, `PersonalCareerCopilot`).
3. Cliquez sur le nom de l’agent pour ouvrir sa page de détails.

### Étape 4 : ouvrir le Playground

1. La page de l’agent s’ouvre sur l’onglet **Playground** . Si un autre onglet est sélectionné, cliquez sur **Playground**.
2. Vérifiez que le sélecteur de **version** en haut à droite affiche la version que vous venez de déployer.
3. Une interface de discussion s’ouvre.

### Étape 5 : exécuter les mêmes tests de vérification

Répétez les trois tests de la section Playground de VS Code ci-dessus. Comparez chaque réponse avec les résultats locaux du (Module 5) et les résultats du Playground de VS Code (de l’option A ci-dessus).

---

## Vérifications spécifiques au multi-agent

Au-delà de la vérification du bon fonctionnement de base, vérifiez les comportements propres au multi-agent suivants :

### Exécution des outils MCP

| Vérification | Méthode de vérification | Critère de réussite |
|-------|---------------|----------------|
| Les appels MCP réussissent | Les fiches d’écart contiennent des `learn.microsoft.com` URL | De vraies URL, pas des messages de secours |
| Plusieurs appels MCP | Chaque écart de priorité élevée ou/moyenne dispose de ressources | Pas uniquement la première fiche d’écart |
| Le mécanisme de secours MCP fonctionne | Si des URL sont absentes, vérifiez la présence d’un texte de secours | L’agent produit toujours des fiches d’écart (avec ou sans URL) |

### Coordination des agents

| Vérification | Méthode de vérification | Critère de réussite |
|-------|---------------|----------------|
| Les 4 agents se sont exécutés | La sortie contient le score de correspondance ET les fiches d’écart | Le score provient de MatchingAgent, les fiches de GapAnalyzer |
| Exécution séquentielle | Le temps de réponse est raisonnable (< 2 min) | Si > 3 min, recherchez des erreurs dans le journal du terminal |
| Intégrité du flux de données | Les fiches d’écart font référence aux compétences du rapport de correspondance | Aucune compétence inventée qui ne figure pas dans la description de poste |

---

## Grille de validation

Utilisez cette grille pour évaluer le comportement hébergé de votre workflow multi-agent :

| # | Critères | Critère de réussite | Réussi ? |
|---|----------|---------------|-------|
| 1 | **Exactitude fonctionnelle** | L’agent répond à partir du CV et de la description de poste en fournissant un score de correspondance et une analyse des écarts | |
| 2 | **Cohérence de la notation** | Le score de correspondance utilise une échelle de 100 points avec le détail du calcul | |
| 3 | **Exhaustivité des fiches d’écart** | Une fiche par compétence manquante (sans troncature ni regroupement) | |
| 4 | **Intégration des outils MCP** | Les fiches d’écart comprennent de vraies URL Microsoft Learn | |
| 5 | **Cohérence structurelle** | La structure de sortie est identique entre les exécutions locales et hébergées | |
| 6 | **Temps de réponse** | L’agent hébergé répond en moins de 2 minutes pour une évaluation complète | |
| 7 | **Aucune erreur** | Aucune erreur HTTP 500, expiration de délai ou réponse vide | |

> La validation est réussie si les 7 critères sont respectés pour les 3 tests de vérification dans au moins un Playground (VS Code ou portail).

---

## Résolution des problèmes du Playground

| Symptôme | Cause probable | Solution |
|---------|-------------|-----|
| Le Playground ne se charge pas | Le conteneur n’est pas à l’état `active` requis | Retournez au [Module 6](06-deploy-to-foundry.md), vérifiez l’état du déploiement. Patientez si `creating` |
| L’agent renvoie une réponse vide | Le nom du déploiement du modèle ne correspond pas | Vérifiez que `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` correspond à votre modèle déployé |
| L’agent renvoie un message d’erreur | [Autorisation](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC manquante | Attribuez le rôle **[Foundry User](https://aka.ms/foundry-ext-project-role)** (anciennement Azure AI User) à l’échelle du projet |
| Aucune URL Microsoft Learn dans les fiches d’écart | Appel sortant MCP bloqué ou serveur MCP indisponible | Vérifiez si le conteneur peut accéder à `learn.microsoft.com`. Voir [Module 8](08-troubleshooting.md) |
| Une seule fiche d’écart (tronquée) | Bloc « CRITICAL » manquant dans les instructions de GapAnalyzer | Consultez [Module 3, étape 2.4](03-configure-agents.md) |
| Le score de correspondance est très différent du résultat local | Modèle ou instructions déployés différents | Comparez les `agent.yaml` variables d’environnement avec celles de l’environnement local `.env`. Redéployez si nécessaire |
| « Agent introuvable » dans le portail | Déploiement encore en cours de propagation ou ayant échoué | Patientez 2 minutes, puis actualisez. S’il manque toujours, redéployez depuis le [Module 6](06-deploy-to-foundry.md) |

---

### Point de contrôle

- [ ] Agent testé dans le Playground de VS Code : les 3 tests de vérification ont réussi
- [ ] Agent testé dans le [portail Foundry](https://ai.azure.com) Playground : les 3 tests de vérification ont réussi
- [ ] Les réponses sont structurellement cohérentes avec les tests locaux (score de correspondance, fiches d’écart, parcours)
- [ ] Les URL Microsoft Learn sont présentes dans les fiches d’écart (L’outil MCP fonctionne dans l’environnement hébergé)
- [ ] Une fiche d’écart par compétence manquante (sans troncature)
- [ ] Aucune erreur ni expiration de délai pendant les tests
- [ ] Grille de validation remplie (les 7 critères sont satisfaits)

---

**Précédent:** [06 - Déployer sur Foundry](06-deploy-to-foundry.md) · **Suivant:** [08 - Résolution des problèmes →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->