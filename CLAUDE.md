# CLAUDE.md — app « veille. » (dépôt Anorien63/News-App)

Réponds toujours en français. L'utilisateur s'appelle Nahel.

## Ce que c'est
Web app personnelle (PWA) pour iPhone 13, mode sombre, fil façon Instagram, actualités IA et jeux vidéo.
- Site : https://anorien63.github.io/News-App/ (GitHub Pages, source = GitHub Actions). Dépôt public, branche `main`.
- Les articles enregistrés, aimés et lus restent sur l'iPhone (localStorage). Ne jamais proposer de serveur ni de compte.
- Aucun jeton ni donnée personnelle dans le dépôt (il est public).

## Fichiers
- `index.html`, `styles.css`, `app.js` : l'app (JS sans framework). `sw.js` : hors ligne. `manifest.webmanifest`, `icons/`.
- `news.json` : les actus. `collecte.json` : heure de la dernière collecte réussie par thème (écrit par le workflow).
- `prompts/ai.md`, `prompts/games.md` : consignes de collecte données à Claude dans GitHub Actions.
- `scripts/news.py` : `check` (validation), `index` (liste des articles déjà publiés), `merge` (fusion, fenêtre, images, rétention).
- `.github/workflows/veille.yml` (collecte) et `pages.yml` (déploiement). `README.md` : référence du format.

## Fonctionnement des actus
1. `veille.yml` : chaque lundi à 8 h (`0 8 * * 1`, `timezone: Europe/Paris`) ou lancement manuel (thèmes : tous / ai / games). Timeout 150 min.
2. Fenêtre de collecte par thème (heure de Paris) : run planifié ou manuel = du dernier run réussi du thème (`collecte.json`) jusqu'au lancement, 7 jours en arrière au maximum.
3. `claude-code-action@v1`, modèle `claude-sonnet-5-5`, authentifié par le secret **`CLAUDE_CODE_OAUTH_TOKEN`** (jeton d'abonnement, `claude setup-token`). Outils autorisés : WebSearch, WebFetch, Read, Write, Glob, Grep ; retirés : Bash, Edit, MultiEdit, NotebookEdit, Task. Claude écrit uniquement `tmp/new-ai.json` et `tmp/new-games.json`.
4. `news.py merge` fusionne : un thème par fichier, articles hors fenêtre refusés, doublons retirés (même id, ou même url ET même mot-clé `hl`), rétention de 8 jours (jour courant + 7 précédents), récupération de l'image `og:image` de la page source (150 pages max par fusion ; page illisible = nouvel essai au run suivant ; `""` = pas d'image).
5. Commit de `news.json` + `collecte.json`, puis `pages.yml` vérifie (`news.py check`) et déploie. Un `news.json` cassé bloque la publication, la version en ligne reste intacte.
6. Si un thème échoue, l'autre est publié et le run passe en rouge.

Les deux tâches planifiées Claude d'origine (`trig_011FGNTnbDDZYfbVSdYPNw9P`, `trig_01VbEjWi6NNPRQz3jyaPAZAy`) sont DÉSACTIVÉES : ne jamais les réactiver ni en recréer. Une collecte manuelle se fait via Actions → Veille hebdomadaire → Run workflow.

## Format de `news.json` (référence : README.md)
`{ "version": 1, "updatedAt": "<ISO Paris>", "items": [...] }`. Article : `id` (AAAA-MM-JJ-slug), `theme` (ai|games), `source`, `date` (dans la fenêtre), `dateLabel?`, `headline {pre, hl, post}` (4 à 9 mots), `summary`, `detail?`, `tags[]`, `points[]?`, `url` (page de l'article), `image?` et `imageAlt?` (écrits UNIQUEMENT par `news.py`, jamais à la main ni par Claude).
Catégories (`tags`, mêmes listes dans `app.js` CATEGORIES et `news.py` CATEGORIES) :
- ai : modeles, design, code, agents, business
- games : pc, playstation, xbox, nintendo, mobile, industrie, evenements

## App : règles à respecter
- Mode sombre (fond #121214), accent orange #FF7A1A (clair #FFB27A), texte blanc.
- Accessibilité : VoiceOver, Dynamic Type, cibles 44 px, contrastes, alt des images. Repli sans image toujours fonctionnel. Fonctionnement hors ligne.
- Défilement naturel de la page (pas de scroll-snap), toucher le logo = retour en haut. Carte entière cliquable (hors boutons et liens). Catégories favorites en haut, multi-sélection, mémorisées par thème.
- Vue détail : barre « Retour » `position: fixed`, opaque, couvre la zone de la barre d'état.
- Service worker : réseau d'abord pour tout (`cache: 'no-cache'`), cache seulement hors ligne. **Incrémenter `CACHE` dans `sw.js` (actuellement `veille-v8`) à chaque modification d'un fichier de l'app**, puis rappeler à Nahel de fermer et rouvrir l'app deux fois sur l'iPhone.
- Test local : Chromium de bureau n'a pas de safe-area ; simuler `--safe-top: 47px`.

## À ne jamais faire
- Inventer un fait, une date, un lien ou une image ; écrire le champ `image` soi-même.
- Modifier les articles d'un thème depuis la collecte de l'autre.
- Mettre un jeton ou une clé dans le dépôt.
- Réactiver ou recréer les tâches planifiées Claude pour la veille.
- Demander à Claude, dans les prompts de collecte, d'utiliser Bash/Edit/git, ni plafonner le nombre d'articles.

## Diagnostic « l'app n'est pas à jour »
1. Dernier run « Veille hebdomadaire » : étape en échec (jeton `CLAUDE_CODE_OAUTH_TOKEN`, limites de l'abonnement, collecte IA/jeux, fusion, commit).
2. Run « Déploiement de l'app ».
3. `python3 scripts/news.py check` sur `main`.
Un article manquant peut avoir été refusé « hors de la fenêtre de collecte » (journal de l'étape Fusionner ; vérifier `collecte.json`). Une image manquante n'est pas une panne.

## Historique des décisions
- Pas de compilation App Store : PWA installée depuis Safari, hébergée sur GitHub Pages.
- Collecte passée de tâches planifiées Claude à GitHub Actions (le repo ne pouvait pas être autorisé en écriture dans les tâches).
- Authentification : clé API puis jeton d'abonnement (30/11/2026). Une clé API doit être rattachée à un workspace (clé d'organisation = erreur HTTP 400).
- Actions mises à jour pour Node 24 (checkout v6, configure-pages v6, upload-pages-artifact v5, deploy-pages v5).
- Dernier point en attente : confirmation sur iPhone que la barre « Retour » du détail couvre bien la barre d'état.
