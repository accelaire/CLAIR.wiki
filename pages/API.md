### Documentation

La base URL locale : `http://localhost:3001`

La documentation complète des endpoints (schémas, paramètres, exemples de réponse) est disponible via **Swagger** :
- En local : `http://localhost:3001/docs/static/index.html`
- En production : [clair-production.up.railway.app/docs/static/index.html](https://clair-production.up.railway.app/docs/static/index.html)

L'API CLAIR est également référencée sur data.gouv.fr : [API CLAIR — Transparence Politique](https://www.data.gouv.fr/dataservices/api-clair-transparence-politique)

### Cache

L'API utilise un cache Redis avec des TTL adaptés par endpoint :
- Homepage : 27h (survit au cycle sync quotidien + marge de rebuild)
- Scrutins / Dossiers : 1h
- Lobbying / Analytics : 12h

Un cache warming s'exécute après chaque sync pour pré-charger les pages les plus consultées.
