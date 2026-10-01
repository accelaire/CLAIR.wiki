L'API est un serveur Fastify (`apps/api`) qui lit la base PostgreSQL par Prisma et met ses réponses en cache dans Redis. Elle est **publique, sans authentification et en lecture seule** : l'ingestion écrit dans la base directement, pas par l'API.

### Adresses

| | Production | Local |
|---|---|---|
| Base | `https://api.clair.vote` | `http://localhost:3001` |
| Documentation Swagger | [api.clair.vote/docs](https://api.clair.vote/docs) | `http://localhost:3001/docs` |

Toutes les routes métier sont sous le préfixe `/api/v1`. La documentation Swagger (OpenAPI) détaille les paramètres et les schémas de réponse de chaque route. L'API est aussi référencée sur data.gouv.fr : [API CLAIR, transparence politique](https://www.data.gouv.fr/dataservices/api-clair-transparence-politique).

### Routes

| Préfixe | Routes |
|---|---|
| `/parlementaires`, `/deputes`, `/senateurs` | `/`, `/groupes`, `/legislatures`, `/sessions`, `/historique-carriere`, `/compare`, `/:slug`, `/:slug/stats`, `/:slug/rank`, `/:slug/votes`, `/:slug/amendements`, `/:slug/interventions`. Mêmes routes sur les trois préfixes : `/deputes` et `/senateurs` sont restreints à une chambre. Pour une personne passée par les deux chambres, `/:slug/votes`, `/:slug/amendements` et `/:slug/interventions` acceptent `?chambre=assemblee` ou `senat`. |
| `/groupes` | `/`, `/:chambre/:slug`, `/:chambre/:slug/stats`, `/:chambre/:slug/votes`, `/:chambre/:slug/alliances`, `/:chambre/:slug/thematiques`, `/:chambre/matrice-alliances` |
| `/scrutins` | `/`, `/tags`, `/annees`, `/periodes`, `/importants`, `/:numero`, `/:numero/votes`, `/:numero/interventions`, `/interventions/:id` |
| `/dossiers` | `/`, `/filters`, `/trending`, `/:uid`, `/:uid/chronologie`, `/:uid/scrutins`, `/:uid/amendements` |
| `/sujets` | `/`, `/featured`, `/categories`, `/:slug`, `/:slug/archive`, `/:slug/documents-lies`, `/:slug/dossiers`, `/:slug/chronologie`, `/:slug/scrutins`, `/:slug/presse`, `/:slug/stats` |
| `/commissions` | `/`, `/:slug`, `/:slug/reunions`, `/:slug/dossiers` |
| `/agenda` | `/`, `/evenements`, `/:uid`, `/:uid/debat` |
| `/lobbying` | `/`, `/secteurs`, `/stats`, `/actions`, `/actions/recent`, `/:id`, `/:id/actions` |
| `/senatoriales` | `/2026`, `/2026/sortants`, `/2026/candidats`, `/2026/resultats`, `/2026/resultats/:departement`, `/2026/elus`, `/2026/elus/:slug` (fiches provisoires des élus avant leur prise de fonction) |
| `/search` | `/`, `/suggest` |
| `/analytics` | `/stats`, `/groupes`, `/voting-trends`, `/top-deputes`, `/lobbying-sectors`, `/scrutins`, `/dissidents`, `/themes`, `/controverses`, `/lobbying-top` |
| `/homepage` | `GET /` ; `POST /warm` (réservé au trafic interne) |
| `/sitemap` | `/` (données du sitemap du site) |
| `/feedback` | `POST /` : retour anonyme depuis le site |

Hors préfixe : `/health`, `/health/ready`, `/health/live`, `/docs`, et `/robots.txt` (qui interdit l'indexation du domaine de l'API).

La seule route publique qui écrit est `POST /api/v1/feedback` (champs : `type` obligatoire parmi `bug`, `idee`, `autre` ; `sentiment`, `message` jusqu'à 2 000 caractères, `email`, `page` facultatifs). Le retour est enregistré dans `feedbacks` et, si `FEEDBACK_DISCORD_WEBHOOK_URL` est défini, notifié sur Discord.

### Limites de débit

Trois niveaux d'accès, distingués par le secret partagé `CLAIR_INTERNAL_SECRET` (en-tête `x-clair-internal`), qui ne quitte jamais les serveurs de CLAIR :

| Niveau | Qui | Limite |
|---|---|---|
| Interne | Rendu serveur du site, sitemap, ingestion (secret, sans IP de visiteur) | Aucune |
| Navigateur relayé | Visiteur du site : ses appels passent par le proxy Next `/api/v1/[...path]`, qui ajoute le secret et l'IP du visiteur (`x-clair-client-ip`) | 60 requêtes par minute et par IP de visiteur |
| Anonyme | Tout autre appel, y compris les appels directs à `api.clair.vote` | 10 requêtes par minute et par IP |

Règles supplémentaires pour le niveau anonyme :

- les User-Agent `node` et `undici` exacts sont refusés (403) : identifier son client par un User-Agent descriptif ;
- 30 réponses 429 en 5 minutes entraînent un blocage de l'IP pendant 1 heure.

Les routes `/health` sont exclues de la limitation. Les compteurs sont stockés dans Redis ; si Redis est indisponible, la limitation est désactivée plutôt que de bloquer. Pour un usage intensif de l'API : [contact@clair.vote](mailto:contact@clair.vote).

### Cache Redis

Chaque route met sa réponse en cache avec une durée de vie propre :

| Module | Durée de vie |
|---|---|
| Page d'accueil | 27 h (bloc « à venir » : 15 min) |
| Parlementaires | 1 h ou 12 h selon la route |
| Scrutins | 1 h (liste) ; 12 h (tags, scrutins importants) ; 24 h (années, périodes) |
| Dossiers | 1 h |
| Sujets | 1 h ; 12 h (sujets mis en avant, catégories) ; presse : 3 h, ou 15 min si vide |
| Groupes | 1 h ou 12 h selon la route |
| Commissions | 12 h ; 1 h pour ce qui dépend des réunions |
| Agenda | 1 h |
| Sénatoriales | 1 h ; résultats : 1 min |
| Lobbying, analytics | 12 h |
| Sitemap | 24 h |

Le batch nocturne ne reconstruit que la page d'accueil (voir [L'orchestrateur d'ingestion](L'orchestrateur-d'ingestion#5-cache-de-la-page-daccueil)) ; les autres entrées expirent d'elles-mêmes. Après une correction massive de données, il faut purger les clés concernées dans Redis pour qu'elle soit visible immédiatement.

Au démarrage en production, l'API préchauffe séquentiellement quelques routes : page d'accueil, premières pages de députés, sénateurs et scrutins, groupes, statistiques et secteurs du lobbying.

### Données non exposées

Quelques tables et colonnes ne sortent par aucune route (texte des articles, cosignataires d'un amendement, colonnes techniques, dates de naissance des candidats…). La liste exacte, mesurée sur toutes les routes, est sur la page [BDD Prisma](BDD-Prisma#ce-que-lapi-nexpose-pas).

### Autres comportements

- **Compression** gzip ou deflate des réponses de plus de 1 Ko (`@fastify/compress`).
- **En-têtes de sécurité** avec `@fastify/helmet` (politique CSP en production).
- **CORS** : en production, seules les origines listées dans `CORS_ORIGIN` sont autorisées ; en développement, toutes.
- **Nom des groupes** : l'API renvoie dans `nom` le libellé d'usage (`nom_court`) quand il existe, plutôt que le sigle figé de la source (voir [BDD Prisma](BDD-Prisma)).

### Variables d'environnement lues par l'API

`DATABASE_URL`, `REDIS_URL`, `PORT` (défaut 3001), `HOST` (défaut `0.0.0.0`), `NODE_ENV`, `LOG_LEVEL`, `API_URL` (URL annoncée dans Swagger), `CORS_ORIGIN`, `CLAIR_INTERNAL_SECRET`, `FEEDBACK_DISCORD_WEBHOOK_URL`, `PUBLIC_APP_URL` (lien vers le site dans la notification de retour), et `SENATORIALES_HORLOGE` (rejouer une soirée électorale à une heure simulée, ignorée en production).
