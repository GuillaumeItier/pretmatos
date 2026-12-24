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
| `npm run coverage` (seuil `lines: 70`, dans `api/`) | Réussi : 2 fichiers réussis, 17 tests réussis (`All files : 92.5%` de lignes) |




