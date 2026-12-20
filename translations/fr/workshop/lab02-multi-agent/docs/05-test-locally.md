# Module 5 - Tester localement

⏱️ ~15 min

Dans ce module, vous exécutez localement le workflow multi-agent, le testez avec Agent Inspector et vérifiez que les quatre agents et l’outil MCP fonctionnent correctement avant le déploiement.

---

## Étape 1 : Démarrer le serveur d’agents

### Option A : Utiliser la tâche VS Code (recommandé)

1. Ouvrez `workshop/lab02-multi-agent/PersonalCareerCopilot/` comme dossier VS Code.
2. Appuyez sur `Ctrl+Shift+P` → saisissez **Tasks: Run Task** → sélectionnez **Run Agent HTTP Server**.
3. La tâche démarre le serveur avec debugpy attaché sur le port `5679` et l’agent sur le port `8088`.
4. Attendez que la sortie affiche le message de démarrage, suivi du message indiquant que le serveur lui-même est prêt (d’autres lignes de journal peuvent apparaître entre les deux):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Option B : Utiliser F5 (mode débogage)

1. Appuyez sur `F5` → sélectionnez **Debug Local Agent HTTP Server**.
2. Le serveur démarre avec la prise en charge complète des points d’arrêt ; utile pour examiner les réponses MCP ou les sorties des agents.

---

## Étape 2 : Ouvrir Agent Inspector

1. Appuyez sur `Ctrl+Shift+P` → saisissez **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector s’ouvre sous forme de panneau VS Code connecté à `http://localhost:8088`.
3. Vous devriez voir l’interface de l’agent prête à recevoir des messages.

![Agent Inspector ouvert et prêt - Playground affiche le message de bienvenue](../../../../../translated_images/fr/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Si Agent Inspector ne s’ouvre pas:** Assurez-vous que le serveur a complètement démarré (vous voyez le `Running on http://0.0.0.0:8088` journal). Si le port 5679 est occupé, consultez [Module 8 - Dépannage](08-troubleshooting.md).

---

## Étape 2b : (Facultatif) Ouvrir Workflow Visualizer

Foundry Toolkit comprend un **Workflow Visualizer** en temps réel qui montre comment les agents interagissent pendant l’exécution du graphe. C’est particulièrement utile pour le débogage multi-agent.

1. Appuyez sur `Ctrl+Shift+P` → saisissez **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Un nouvel onglet VS Code s’ouvre et affiche le graphe d’exécution en direct.
3. Lorsque vous envoyez des messages dans Agent Inspector, le visualiseur se met automatiquement à jour : les nœuds verts indiquent les agents terminés, et les arêtes animées montrent les données qui circulent entre eux.

> **Conflit de port:** Si le port du visualiseur est déjà utilisé, modifiez-le dans les paramètres VS Code → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Étape 3 : Exécuter les tests de fumée

Exécutez ces deux tests dans l’ordre. Chacun teste progressivement une plus grande partie du workflow.

### Test 1 : CV de base + description de poste

Collez ce qui suit dans Agent Inspector :

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Structure de sortie attendue:**

La réponse doit contenir les sorties des quatre agents dans l’ordre :

1. **Sortie de Resume Parser** - Deux sections étiquetées : `[PARSED RESUME]` (profil du candidat avec les compétences regroupées) et `[JOB DESCRIPTION PASS-THROUGH]` (texte JD mot pour mot transmis à JD Agent)
2. **Sortie de JD Agent** - Exigences structurées, avec séparation entre compétences requises et souhaitées
3. **Sortie de Matching Agent** - Score d’adéquation (0-100) avec détail, compétences correspondantes, compétences manquantes, lacunes
4. **Sortie de Gap Analyzer** - Une fiche de lacune par compétence manquante, chacune avec des URL Microsoft Learn

![Agent Inspector affichant la réponse complète avec le score d’adéquation, les fiches de lacunes et les URL Microsoft Learn](../../../../../translated_images/fr/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panneau de réponse d’Agent Inspector affichant des ressources d’apprentissage avec des liens Microsoft Learn](../../../../../translated_images/fr/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Points à vérifier dans le test 1

| Vérification | Résultat attendu | Réussi ? |
|-------|----------|-------|
| La réponse contient un score d’adéquation | Nombre entre 0 et 100 avec détail | |
| Les compétences correspondantes sont répertoriées | Python, CI/CD (partiel), etc. | |
| Les compétences manquantes sont répertoriées | Azure, Kubernetes, Terraform, etc. | |
| Il existe des fiches de lacunes pour chaque compétence manquante | Une fiche par compétence | |
| Des URL Microsoft Learn sont présentes | Liens `learn.microsoft.com` réels | |
| Aucun message d’erreur dans la réponse | Sortie structurée propre | |

### Test 2 : Cas limite - candidat très bien adapté

Collez un CV qui correspond étroitement à la JD afin de vérifier que GapAnalyzer gère les scénarios de forte adéquation :

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Comportement attendu:**
- Le score d’adéquation doit être de **80+** (la plupart des compétences correspondent)
- Les fiches de lacunes doivent se concentrer sur le perfectionnement/et la préparation aux entretiens plutôt que sur l’apprentissage des fondamentaux
- Les instructions de GapAnalyzer indiquent : « Si le score d’adéquation >= 80, concentrez-vous sur le perfectionnement/et la préparation aux entretiens »

---

## Étape 4 : Tester avec vos propres données (facultatif)

Essayez de coller votre propre CV et une véritable description de poste. Cela permet de vérifier que :

- Les agents gèrent différents formats de CV (chronologique, fonctionnel, hybride)
- JD Agent gère différents styles de JD (listes à puces, paragraphes, structurés)
- L’outil MCP renvoie des ressources pertinentes pour des compétences réelles
- Les fiches de lacunes sont personnalisées selon votre profil

> **Confidentialité - Parcours A (Foundry cloud):** Le texte du CV et de la JD est envoyé à votre déploiement Azure OpenAI pour l’inférence. Il n’est ni journalisé ni stocké par l’infrastructure de l’atelier. Utilisez des noms fictifs (par ex., « Jane Doe ») si vous préférez.
>
> **Confidentialité - Parcours B (Foundry Local):** Les inférences des quatre agents s’exécutent entièrement sur votre appareil. Le texte de votre CV et de la description de poste **ne quitte jamais votre machine**. Le seul appel sortant est celui de l’outil MCP qui récupère des ressources depuis `https://learn.microsoft.com/api/mcp`; cette requête contient uniquement le nom de la compétence, et non vos données personnelles.

---

### Point de contrôle

- [ ] Serveur démarré avec succès sur le port `8088` (le journal affiche `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector ouvert et connecté à l’agent
- [ ] Test 1 : réponse complète avec score d’adéquation, compétences correspondantes et/compétences manquantes, fiches de lacunes et URL Microsoft Learn
- [ ] Test 2 : le candidat très bien adapté obtient un score de 80+ avec des recommandations axées sur le perfectionnement
- [ ] Toutes les fiches de lacunes sont présentes (une par compétence manquante, sans troncature)
- [ ] Aucune erreur ni trace de pile dans le terminal du serveur

---

**Précédent:** [04 - Modèles d’orchestration](04-orchestration-patterns.md) · **Suivant:** [06 - Déployer sur Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->