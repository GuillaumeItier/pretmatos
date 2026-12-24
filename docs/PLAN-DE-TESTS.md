# PLAN DE TESTS


| Route ou règle | Test unitaire ? | Test d'intégration ? | Commentaire |
|---|---|---|---|
| `GET /api/health` | Oui | Non | |
| `GET /api/materiels` | Oui | Non | |
| `POST /api/prets` | Oui | Non | |
| `PUT /api/prets/:id/retour` | Oui | Non | |
| `validerEmprunteur` | Oui | Non | |
| `validerId` | Oui | Non | |
| `verifierDisponible` | Oui | Non | |
| `liste le matériel du jeu de données, tout disponible` | Non | Oui | |
| `enregistre un prêt et rend le matériel indisponible` | Non | Oui | |
| `refuse de prêter un matériel déjà prêté (409)` | Non | Oui | |
| `enregistre le retour : le matériel redevient disponible` | Non | Oui | |
