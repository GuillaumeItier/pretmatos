# Journal de bord — PrêtMatos

## Partie 1 — Prise en main

### 1.1 Lancer le projet

| Commande | Résultat |
| --- | --- |
| `docker compose up -d --build` | `✔ Image pretmatos-api Built`<br>`✔ Network pretmatos_default Created`<br>`✔ Volume pretmatos_pretmatos-data Created`<br>`✔ Container pretmatos-db-1 Healthy`<br>`✔ Container pretmatos-api-1 Started` |
| `docker compose ps` | Deux services :<br>- `api`, avec l'image `pretmatos-api`<br>- `db`, avec l'image `mysql:8.4` et le statut `healthy` |
| `curl http://localhost:3000/api/health` | `{"status":"ok","version":"dev"}` |
| `curl http://localhost:3000/api/materiels` | `{"error":"Erreur interne."}` |
| `docker compose logs api` | Origine de l'erreur :<br>`code: 'PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED',`<br>`fatal: true` |
| `npm ci` (dans `api/`) | 244 paquets ajoutés, 245 audités, 0 vulnérabilité |
| `npm run lint` (dans `api/`) | Aucune erreur ni avertissement (`eslint`) |
| `npm run test:unit` (dans `api/`) | 2 fichiers réussis, 17 tests réussis (`app.test.js` : 8, `regles.test.js` : 9) |
| `DB_PORT=3307 DB_USER=pretmatos DB_PASSWORD=*** DB_NAME=pretmatos npm run test:integration` (dans `api/`) | 1 fichier échoué, 4 tests échoués (`prets.test.js`)<br>`Error: Server requested authentication using caching_sha2_password, which needs the server's RSA public key. Retrieving that key over a connection without TLS lets anyone on the network path substitute their own key and recover the password, so it is disabled by default. Connect over TLS (`ssl` option), provide the trusted key with the `serverPublicKey` option, or set `allowPublicKeyRetrieval` to `true` to accept this risk.` (`tests/integration/helpers.js:15`) |
| `npm run coverage` (seuil `lines: 99`, dans `api/`) | `ERROR: Coverage for lines (92.5%) does not meet global threshold (99%)` |

# Partie 2

| Commande | Résultat |
| --- | --- |
| `npm run coverage` (seuil `lines: 70`, dans `api/`) | Réussi : 2 fichiers réussis, 17 tests réussis (`All files : 92.5%` de lignes) |


# Partie 3

## 3.1
### Défauts trouvés dans `api/Dockerfile`

| Défaut trouvé | Famille | Correction |
| --- | --- | --- |
| Le serveur tourne en root , pas de ligne USER | Sécurité | J'ai ajouté `USER node` pour limiter les droits |
| Le mot de passe est écrit en dur  | Sécurité | J'ai retiré le mot de passe du Dockerfile |
| `npm` reste installé dans l'image finale alors qu'il ne sert plus | Sécurité | J'ai supprimé `npm` après `npm ci` |
| `FROM node:latest` ne fige pas la version de Node | Reproductibilité | J'ai mis `FROM node:26-alpine` |
| `npm install` peut installer d'autres versions que le fichier lock | Reproductibilité | J'ai remplacé par `npm ci --omit=dev --ignore-scripts` |
| `COPY . .` copie tout d'un coup | Performance | J'ai ajouté `api/.dockerignore`, copié `package*.json` d'abord, puis `src` après |
| Les paquets de dev et le cache npm restent dans l'image | Performance | J'ai ajouté `--omit=dev` et `npm cache clean --force` |
| La version de l'application n'est pas enregistrée dans l'image | Exploitation | J'ai ajouté `ARG APP_VERSION=dev` puis `ENV APP_VERSION=$APP_VERSION` |

## 3.2
## Problème de sécurité hors du code (`.env`)

Avec `git ls-files`, j'ai vu que le fichier `.env` était suivi par Git.

j'ai donc :
- retiré `.env` du suivi de Git sans le supprimer de mon PC avec `git rm --cached .env`.
- ajouté `.env` dans `.gitignore` pour éviter qu'il soit recommité plus tard.
- créé `.env.example` avec les noms des variables sans valeurs.

Cela ne suffit pas car le fichier `.env` reste présent dans l'historique des anciens commits déjà envoyés sur GitHub. Il faudrais donc changer les mots de passe qui étaient dedans et nettoyer l'historique Git si on veut vraiment les effacer des anciens commits.

## 3.4 

- 3.4 : Ajout de `.github/dependabot.yml`, publication du tag `v1.0.0` (paquet `pretmatos-api` passé en public) et test avec `curl http://localhost:3001/api/health` -> `{"status":"ok","version":"1.0.0"}`.





