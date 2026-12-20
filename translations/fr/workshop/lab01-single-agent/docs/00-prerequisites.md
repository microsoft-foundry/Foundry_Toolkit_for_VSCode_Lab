# Module 0 - Introduction

⏱️ ~10 min

> [!WARNING]
> **Aperçu et limites:** [Agents hébergés](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) sont actuellement en **préversion publique** - déconseillée pour les charges de travail en production. Tenez compte des points suivants :
> - **Le nombre de régions prises en charge est limité** - vérifiez la [disponibilité des régions](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) avant de créer des ressources. Si vous choisissez une région non prise en charge, le déploiement échouera.
> - Le `agent-framework-foundry-hosting` package est en préversion - les API peuvent changer d'une version à l'autre.
> - Limites de mise à l'échelle : les agents hébergés prennent en charge de 0 à 5 réplicas (y compris la mise à l'échelle jusqu'à zéro).
> - Certaines fonctionnalités présentées dans cet atelier peuvent changer à mesure que le service approche de la disponibilité générale.

## Ce que vous allez créer

Dans cet atelier, vous allez créer un **"Explique comme si je m'adressais à un dirigeant"** agent hébergé par IA qui transforme des mises à jour techniques complexes en résumés destinés aux dirigeants, rédigés en langage clair.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**L'agent utilise:**
- **Microsoft Agent Framework** - pour la logique et la structure de l'agent
- **Foundry Toolkit for VS Code** - pour créer le squelette, effectuer des tests en local et déployer l'agent
- **Un modèle d'IA** (par exemple, `gpt-4.1-mini/gpt-5-mini`) - pour générer les résumés

À la fin de ce labo, vous disposerez d'un agent fonctionnel que vous pourrez tester en local avec Agent Inspector et, si vous le souhaitez, déployer dans le cloud.

---

## Que sont les agents hébergés ?

Un **agent hébergé** est un agent d'IA exécuté en tant que service géré dans Microsoft Foundry. Au lieu de gérer votre propre infrastructure, vous empaquetez le code de votre agent dans un conteneur et Foundry se charge de la mise à l'échelle, de l'hébergement et de l'exposition de l'agent via un point de terminaison HTTP standard.

| Concept | Signification |
|---------|--------------|
| **Agent** | Votre code Python qui reçoit un message utilisateur, appelle un modèle d'IA et renvoie une réponse structurée |
| **Hébergé** | Foundry exécute votre conteneur pour vous - pas de machines virtuelles, pas de Kubernetes, aucune infrastructure à gérer |
| **Protocole de réponses** | Une API HTTP standard (`POST /responses`) que n'importe quel client peut appeler pour interagir avec votre agent |
| **Agent Inspector** | Une interface de test locale (intégrée à Foundry Toolkit) qui vous permet de discuter avec votre agent avant son déploiement |

Dans cet atelier, vous partirez de zéro pour créer un agent entièrement hébergé - ou vous arrêterez aux tests locaux si vous le préférez.

---

## Choisissez votre parcours

> ⚠️ **Choisissez un parcours avant de continuer.** Votre choix détermine les outils à installer et les modules concernés. Si vous obtenez un abonnement, vous pourrez passer ultérieurement du parcours B au parcours A.

<details open>
<summary><strong>🅰️ Parcours A - Cloud Azure (abonnement Azure requis)</strong></summary>

| | Détails |
|---|---|
| **À qui s'adresse ce parcours ??** | Vous disposez d'un abonnement Azure actif et pouvez créer des ressources Foundry |
| **Modèle** | Azure OpenAI via Foundry (par exemple, `gpt-4.1-mini/gpt-5-mini`) |
| **Modules couverts** | Tous les modules (00–07) |
| **Déployer dans le cloud?** | ✅ Oui - déploiement complet de bout en bout |

</details>

<details open>
<summary><strong>🅱️ Parcours B - Local / offre gratuite (aucun abonnement Azure requis)</strong></summary>

| | Détails |
|---|---|
| **À qui s'adresse ce parcours ??** | Aux MVP, aux étudiants et à toute personne sans accès à Azure |
| **Modèle** | **Foundry Local** (gratuit, s'exécute sur votre machine) |
| **Modules couverts** | Modules 00–04 (ignorer le déploiement et la vérification dans le cloud) |
| **Déployer dans le cloud?** | ❌ Non - tests locaux uniquement avec Agent Inspector |

</details>

---

## Tous les parcours : outils requis

Installez chacun des outils ci-dessous. Après l'installation, vérifiez qu'il fonctionne en exécutant la commande de vérification.

| # | Outil | Version | Installation | Vérification (Résultat attendu) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Dernière version | [code.visualstudio.com](https://code.visualstudio.com/) | S'ouvre sans erreur |
| 2 | **Python** | 3.12 ou version ultérieure| [python.org/téléchargements](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | Dernière version | ID de l'extension : `ms-windows-ai-studio.windows-ai-studio` | Icône Foundry dans la barre d'activité |
| 4 | **Extension Python pour VS Code** | Dernière version | ID de l'extension : `ms-python.python` | Installée dans le panneau Extensions |

> [!TIP]
> **Conseils d'installation:**
> - **PATH de Python (Windows):** Vérifiez toujours que l'option **"Add Python to PATH"** est cochée sur le premier écran du programme d'installation de Python. Sans cela, `python` ne sera pas reconnu dans votre terminal.
> - **Plusieurs versions de Python:** Si Python 3.10 et 3.12 sont toutes deux installées, utilisez `python3.12 -m venv .venv` pour vous assurer que la bonne version est utilisée dans votre environnement virtuel.
> - **Docker WSL 2 (Windows):** Lors de l'installation de Docker Desktop, vérifiez que le **backend WSL 2** est sélectionné. Docker avec Hyper-V est plus lent et peut causer des problèmes lors de la création de conteneurs Foundry.
> - **Docker ne démarre pas?** Attendez 30 à 60 secondes après le lancement de Docker Desktop. Exécutez `docker info` - si le message « Cannot connect to the Docker daemon » s'affiche, Docker est encore en cours d'initialisation.
> - **Les extensions VS Code ne se chargent pas?** Après avoir installé les extensions, rechargez la fenêtre : `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Utilisateurs de Windows:** Vérifiez que l'option **"Add Python to PATH"** est cochée lors de l'installation de Python.



**Suivant:** [01 - Configuration →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->