# Module 7 - Récapitulatif et prochaines étapes

⏱️ ~5 min

**Félicitations!** Vous avez créé, testé et (si vous avez suivi le parcours A) déployé un agent IA hébergé à l’aide de Microsoft Foundry et de Foundry Toolkit pour VS Code.

---

## Ce que vous avez créé

Un **"Explique-moi comme si j’étais un cadre dirigeant"** agent qui :
- Reçoit des rapports d’incidents techniques ou des mises à jour opérationnelles via HTTP (`POST /responses`)
- Les traduit en résumés destinés aux cadres dirigeants, dans un langage clair
- Suit un format de sortie structuré (Ce qui s’est passé / Impact sur l’activité / Prochaine étape)
- Refuse les demandes hors sujet et les tentatives d’injection de prompt
- Fonctionne comme un agent hébergé conteneurisé dans Microsoft Foundry Agent Service

---

## Concepts clés appris

| Concept | Ce que vous avez mis en pratique |
|---------|-------------------|
| **Architecture d’Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Cycle de vie d’un agent hébergé** | Échafauder → Configurer → Tester localement → Déployer → Vérifier dans le cloud |
| **Ingénierie des prompts système** | Rôle, public, format de sortie, règles, contraintes de sécurité et exemples |
| **Différences entre local et hébergé** | Identité (identifiants personnels ou identité managée), point de terminaison, chemin réseau |
| **Limites de sécurité** | Défense contre l’injection de prompt, respect du rôle, gestion élégante des cas limites |
| **Flux de travail de Foundry Toolkit** | Création de projet, déploiement de modèle, échafaudage d’agent, Agent Inspector, déploiement en un clic |

---

## Ce que vous avez accompli

### Parcours A (Abonnement Foundry)

- [x] Vous avez configuré Foundry Toolkit et créé un projet Foundry avec un modèle déployé
- [x] Vous avez échafaudé un agent hébergé avec une structure de projet générée automatiquement
- [x] Vous avez rédigé des instructions structurées pour l’agent avec des règles de sécurité
- [x] Vous avez effectué des tests locaux avec 3 scénarios fonctionnels (Agent Inspector)
- [x] Vous avez déployé l’agent dans Foundry Agent Service (conteneurisé)
- [x] Vous avez vérifié dans l’environnement de test cloud avec 4 tests de sécurité portant sur des/cas limites

### Parcours B (Foundry Local)

- [x] Vous avez configuré Foundry Toolkit avec un point de terminaison de modèle local
- [x] Vous avez échafaudé un projet d’agent hébergé
- [x] Vous avez rédigé des instructions structurées pour l’agent avec des règles de sécurité
- [x] Vous avez effectué des tests locaux avec 3 scénarios fonctionnels
- [x] Vous avez validé le comportement de l’agent sans avoir besoin de ressources cloud

---

## Prochaines étapes

### Poursuivre l’apprentissage

| Ressource | Description |
|----------|-------------|
| **[Atelier 02 - Orchestration multi-agents](../../lab02-multi-agent/docs/README.md)** | Créez un flux de travail à 4 agents (Évaluation de l’adéquation entre CV et offre d’emploi) à l’aide de modèles d’orchestration |
| **[Ajouter des outils à votre agent](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Connectez des API, des bases de données ou des fonctions personnalisées via le catalogue d’outils |
| **[Ajouter des connaissances (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Ancrez les réponses de votre agent dans des documents, des banques vectorielles ou des recherches Bing |
| **[Documentation Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Référence complète de la plateforme |
| **[Référence du SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Documentation de l’API pour le `agent-framework` package |
| **[Foundry Toolkit - Nouveautés](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Notes de version et journal des modifications de l’extension |

### Idées pour améliorer votre agent

- **Ajouter un outil de date** - Permettre à l’agent d’inclure le contexte « à la date d’aujourd’hui » dans ses résumés
- **Se connecter à une base de données d’incidents** - Récupérer les détails réels des incidents au moyen d’une fonction outil
- **Ajouter un outil d’ancrage Bing** - Permettre à l’agent de rechercher des actualités récentes pour obtenir du contexte supplémentaire
- **Essayer différents modèles** - Comparer la qualité des réponses `gpt-4.1` par rapport à `gpt-4.1-mini` celle d’autres modèles
- **Évaluer avec Foundry** - Utiliser la fonctionnalité Évaluations pour mesurer la qualité de l’agent à grande échelle

### Pour les utilisateurs du parcours B : passer au déploiement cloud

Lorsque vous serez prêt à déployer dans le cloud :
1. Obtenir un abonnement Azure ([azure.microsoft.com/gratuit](https://azure.microsoft.com/free/))
2. Suivre [Module 01, Configuration](01-setup.md#step-2-set-up-based-on-your-access) (créer un projet, déployer un modèle, attribuer des rôles RBAC)
3. Mettre à jour votre `.env` avec le point de terminaison du projet Foundry et le nom du déploiement du modèle
4. Poursuivre à partir du [Module 05 - Déployer dans Foundry](05-deploy-to-foundry.md)

---

## Nettoyer les ressources (facultatif)

Si vous souhaitez supprimer les ressources Azure créées pendant cet atelier :

### Option 1 : supprimer le groupe de ressources (supprime tout)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Option 2 : supprimer uniquement l’agent hébergé

1. Ouvrez [ai.azure.com](https://ai.azure.com) → votre projet → **Créer** → **Agents**.
2. Cliquez sur votre agent → cliquez sur **Supprimer**.

### Option 3 : supprimer le déploiement du modèle

1. Dans la barre latérale de Foundry, développez votre projet → **Modèles**.
2. Faites un clic droit sur le déploiement du modèle → **Supprimer**.

> **Remarque sur les coûts:** Les agents hébergés entraînent des coûts uniquement lorsqu’ils sont en cours d’exécution. Si vous arrêtez ou supprimez l’agent, aucuns frais récurrents ne sont facturés. Le déploiement du modèle peut entraîner de faibles frais pour la capacité réservée : supprimez-le si vous n’en avez plus besoin.

---

**Précédent:** [06 - Vérifier dans l’environnement de test](06-verify-in-playground.md) · **Suivant:** [08 - Dépannage (Référence) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->