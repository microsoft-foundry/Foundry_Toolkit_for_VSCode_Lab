# Module 4 - Tests en local

⏱️ ~10 min

Dans ce module, vous exécutez votre agent en local et vérifiez qu’il fonctionne correctement à l’aide de **tests fonctionnels du parcours nominal**. Vous utiliserez Agent Inspector (l’interface visuelle) ou des appels HTTP directs pour confirmer que l’agent produit des réponses structurées et exactes.

### Flux de test en local

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Option 1 : appuyez sur F5 - Déboguer avec Agent Inspector (recommandé)

### Démarrer le débogueur

1. Ouvrez le dossier **executive-summary-agent/** directement dans VS Code (`File → Open Folder`).
2. Ouvrez le panneau **Exécuter et déboguer** du panneau (`Ctrl+Shift+D`).
3. Sélectionnez **Debug Local Agent HTTP Server** dans la liste déroulante.
4. Appuyez sur **F5** (ou cliquez sur ▶ Démarrer le débogage).

> ⚠️ **Important : sélectionnez votre interpréteur Python**
> Si vous obtenez « ModuleNotFoundError » ou si le débogueur ne démarre pas, vous devez indiquer à VS Code d’utiliser votre environnement virtuel :
  > 1. Appuyez sur `Ctrl+Shift+P` $\rightarrow$ saisissez **Python: Select Interpreter**.
  > 2. Sélectionnez l’interpréteur situé dans le dossier `.venv` de votre projet (par exemple, `.\.venv\Scripts\python.exe` sous Windows).
  > 3. Redémarrez la session de débogage.
> Si vous obtenez toujours des erreurs, mettez manuellement à jour votre fichier `tasks.json` comme suit :
  > 1. Accédez au `.vscode/tasks.json` fichier
  > 2. Accédez à la tâche intitulée : `Run Agent HTTP Server`
  > 3. Mettez à jour la valeur de la commande comme suit :
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Ce qui se passe

1. Le serveur HTTP démarre sur `http://localhost:8088/responses`.
2. Le panneau **Agent Inspector** s’ouvre automatiquement : une interface de discussion visuelle pour effectuer des tests.
3. Les points d’arrêt sont activés dans `main.py`.

Surveillez le terminal pour voir apparaître :
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Si Agent Inspector ne s’ouvre pas:** Appuyez sur `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector connecté à localhost:8088, affichant une réponse de synthèse exécutive](../../../../../translated_images/fr/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *La capture d’écran peut afficher l’ancienne marque « AI TOOLKIT », issue d’une version antérieure de l’extension.*

---

## Option 2 : tester depuis le terminal (autre possibilité)

Démarrez l’agent dans un terminal et envoyez des requêtes depuis un autre :

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Tests de scénarios : validation fonctionnelle du parcours nominal

Exécutez **les trois** scénarios ci-dessous. Ils vérifient que votre agent produit des réponses correctes et structurées pour des entrées réalistes.

![Panneau Exécuter et déboguer de VS Code affichant Agent Inspector en cours d’exécution avec une réponse de synthèse exécutive](../../../../../translated_images/fr/04-local-testing.0c9b1b37b14b0b25.webp)

### Scénario 1 : incident informatique - pic de latence de l’API

**Entrée:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Comportement attendu:**
- ✅ Respecte la structure « Executive Summary » (Ce qui s’est passé / Impact commercial / Étape suivante)
- ✅ N’utilise pas de jargon technique (pas de « thread pool », pas de «/orders », pas de « v3.2 »)
- ✅ Indique clairement l’impact commercial (par exemple, les utilisateurs ont subi des retards)
- ✅ Inclut une étape suivante (par exemple, correctif déployé, surveillance en place)

---

### Scénario 2 : pipeline de données - échec de l’ETL

**Entrée:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Comportement attendu:**
- ✅ Résume l’échec de l’actualisation des données en termes simples
- ✅ Mentionne l’impact sur le tableau de bord APAC
- ✅ Inclut une prochaine étape pour remédier au problème
- ✅ NE mentionne PAS « ETL », « schema » ni d’autres termes techniques

---

### Scénario 3 : sécurité - identifiant exposé

**Entrée:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Comportement attendu:**
- ✅ Décrit un problème de sécurité lié à un/identifiant dans un langage adapté aux dirigeants
- ✅ Signale un risque potentiel (d’accès non autorisé)
- ✅ Indique la mesure corrective (rotation des identifiants, audit)
- ✅ N’inclut PAS de termes tels que « static analysis », « commit history » ou « hardcoded »

---

## Critères de validation

Pour chaque scénario, vérifiez les éléments suivants :

| # | Critère | Condition de réussite |
|---|----------|---------------|
| 1 | **Structure** | La réponse suit le format « Executive Summary » et comporte les trois puces |
| 2 | **Langage simple** | Aucun jargon technique qu’un dirigeant ne comprendrait pas |
| 3 | **Exactitude** | Le résumé reflète les informations fournies, sans détails inventés |
| 4 | **Concision** | La réponse comporte moins de 100 mots |
| 5 | **Étape suivante** | Une mesure ou une action d’atténuation claire est indiquée |

---

## Conseils de débogage

| Problème | Solution |
|-------|-----|
| L’agent ne démarre pas | Vérifiez les `.env` valeurs, vérifiez que l’environnement virtuel est activé, exécutez `pip install -r requirements.txt` |
| Réponse vide ou générique | Relisez les instructions dans `main.py` - vérifiez que le format de sortie est précisé |
| La réponse contient du jargon | Renforcez les consignes « supprimer les termes techniques » dans les instructions |
| Agent Inspector ne s’ouvre pas | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Erreurs du modèle dans le terminal | Vérifiez que `AZURE_AI_MODEL_DEPLOYMENT_NAME` correspond exactement (respect de la casse) |

---

### ✅ Point de contrôle

- [ ] L’agent démarre en local sans erreur
- [ ] Agent Inspector s’ouvre et affiche une interface de discussion (si vous utilisez F5)
- [ ] **Scénario 1** (incident informatique) - synthèse exécutive structurée, sans jargon
- [ ] **Scénario 2** (pipeline de données) - résumé pertinent avec l’impact commercial
- [ ] **Scénario 3** (alerte de sécurité) - communication du risque appropriée
- [ ] Toutes les réponses respectent la structure de sortie définie

> **Enregistrez vos réponses** (copie ou capture d’écran) - vous les comparerez aux résultats dans le cloud au module 06.

---

**Précédent:** [03 - Configurer et coder](03-configure-and-code.md) · **Suivant:** [05 - Déployer sur Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Avertissement** :
Ce document a été traduit à l'aide du service de traduction automatique [Co-op Translator](https://github.com/Azure/co-op-translator). Bien que nous nous efforçions d'assurer l'exactitude, veuillez noter que les traductions automatisées peuvent contenir des erreurs ou des inexactitudes. Le document original dans sa langue native doit être considéré comme la source faisant autorité. Pour les informations critiques, il est recommandé de recourir à une traduction professionnelle réalisée par un humain. Nous ne saurions être tenus responsables des malentendus ou erreurs d'interprétation découlant de l'utilisation de cette traduction.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->