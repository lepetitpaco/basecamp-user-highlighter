# Livrer Basecamp User Highlighter

Recette suivie par `/test-app`, `/preprod`, `/version` et `/prod`. Lire aussi `README.md`.

## Flux

`/forge` → `/test-app` → commit → `/version` → merge → `/prod` (tag `vX.Y.Z`) → CI : release GitHub + stores

## Test

Claude in Chrome sur un compte de test, extension chargée non empaquetée. Ne rien écrire dans Basecamp sans accord. Firefox : `npx web-ext lint` dans Docker.

## Preprod

Aucune.

## Version

1. Relire `README.md` et les textes des stores, en anglais : pas de listes de domaines ou de mots clés. Vraies captures seulement.
2. Numéro dans les trois manifests et une section `## X.Y.Z` dans `CHANGELOG.md` : la CI refuse le tag sinon.

## Prod

Demander avant de pousser le tag `vX.Y.Z` sur `main`. `.github/workflows/release.yml` vérifie les numéros, lance `scripts/package.sh`, crée la release GitHub avec les deux zips (notes = section du changelog), puis :

- **Firefox Add-ons** : `web-ext sign --channel listed`, sans attendre la revue. Secrets `AMO_JWT_ISSUER`, `AMO_JWT_SECRET`.
- **Chrome Web Store** : API v2 (upload puis publish, qui part en revue), compte de service Google. Secrets `CWS_SERVICE_ACCOUNT_KEY`, `CWS_PUBLISHER_ID`, `CWS_EXTENSION_ID`. La toute première version se dépose à la main dans le dashboard : l'API ne crée pas d'item.

Un store sans ses secrets est sauté (notice dans le run), pas en échec. **Réservé à la personne** : les clés API, les secrets du repo et la première soumission Chrome.
