# GEO Citability & AI Search Readiness Engine (n8n + JS ES6)

Pipeline automatisé de **Go-to-Market Engineering** permettant d'auditer en temps réel l'accessibilité technique d'un domaine aux moteurs de recherche IA (ChatGPT, Perplexity, Claude) et de générer des livrables de prospection B2B ancrés sur des preuves vérifiées.

## Architecture du Pipeline
1. **Entrée Duale :** Déclenchement via Webhook REST (`POST /webhook/geo-audit-v1`) ou exécution manuelle.
2. **Collecte Séquentielle :** Requêtes HTTP sur `/robots.txt`, `/llms.txt` et le HTML d'accueil avec détection WAF.
3. **Moteur d'Audit Déterministe (JS ES6 — 0 token LLM) :**
   - Vérification des directives pour 5 crawlers IA (`GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`).
   - Validation syntaxique de `/llms.txt` (norme `llmstxt.org`).
   - Extraction des schémas `JSON-LD` (`Schema.org`), des liens internes vérifiés et du ratio texte statique / HTML.
   - Calcul d'un score sur **100 points**.
4. **Garde-fou Économique (`Score < 80`) :** Si le domaine est déjà optimisé (ex. `payfit.com` à 90/100), l'appel LLM est court-circuité (`0,000 $` dépensé).
5. **Génération Fact-Locked (OpenRouter `openai/gpt-4o`) :** Génération du patch `JSON-LD`, d'une ébauche `/llms.txt` basée uniquement sur les URLs internes vérifiées et d'une accroche outbound de 3 phrases.

## Déploiement rapide
1. Importer `workflow-geo-auditor.json` dans **n8n**.
2. Associer le credential **OpenRouter API** sur le nœud `08A - OpenRouter Fact-Locked Patch`.
3. Activer le workflow (`Active`) et renseigner l'URL de production du webhook dans `index.html`.
