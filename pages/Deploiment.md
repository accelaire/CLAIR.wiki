### Vue d'ensemble

| Composant | Hébergeur | Déclenchement |
|---|---|---|
| Site (`apps/web`) | Vercel, région `cdg1` (Paris) | Projet Vercel |
| API (`apps/api`) | Railway, service « CLAIR » | Déploiement depuis la branche `master` de `accelaire/CLAIR` |
| Batch nocturne | Railway, service « Ingestion nightly » | Cron `0 3 * * *` (UTC) |
| Batch intraday | Railway, service « Ingestion intraday » | Cron `0 6-21/2 * * *` (UTC) |
| PostgreSQL 17 | Railway, service « Postgres » (image `postgres-ssl:17`) | |
| Redis 8.2 | Railway, service « Redis » | |
| DNS | Dynadot | |

L'API et les deux services d'ingestion joignent PostgreSQL et Redis par le réseau privé de Railway (`*.railway.internal`).

### Frontend : Vercel

La configuration versionnée est dans `apps/web/vercel.json` :

- région `cdg1` ;
- en-têtes de sécurité sur toutes les pages (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`) ;
- cache au CDN de Vercel (`Vercel-CDN-Cache-Control`) : 10 min sur les pages de liste (`/deputes`, `/scrutins`, `/sujets`…), 1 h sur les pages de détail, avec `stale-while-revalidate` de 24 h ; 1 min sur `/senatoriales-2026` (10 min de `stale-while-revalidate`), pour les résultats ; le navigateur, lui, revalide à chaque visite (`max-age=0`).

Variables lues par le code du site :

| Variable | Rôle |
|---|---|
| `NEXT_PUBLIC_API_URL` | URL de l'API (défaut `http://localhost:3001`) |
| `NEXT_PUBLIC_APP_URL` | URL publique du site (défaut `https://clair.vote`), pour les liens absolus et le SEO |
| `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` | Domaine déclaré à Plausible |
| `CLAIR_INTERNAL_SECRET` | Secret partagé avec l'API, utilisé côté serveur uniquement (rendu serveur, sitemap, proxy `/api/v1`). Ne jamais le préfixer par `NEXT_PUBLIC_`. |

`API_URL` et `CLAIR_INTERNAL_SECRET` sont déclarées dans `globalEnv` de `turbo.json` : sans cela, Turborepo ne les transmettrait pas au build sur Vercel. Le formulaire de don HelloAsso est intégré par une URL écrite dans le code (`app/soutenir/page.tsx`) ; aucune variable n'est nécessaire.

**DNS** (zone gérée chez Dynadot) :

```
Type    Nom     Valeur
A       @       76.76.21.21              (Vercel)
CNAME   www     cname.vercel-dns.com     (Vercel, redirige vers clair.vote)
CNAME   api     <domaine Railway du service API>
```

### API : Railway

- Image construite depuis le **`Dockerfile` à la racine** du dépôt (Node 20 Alpine, build pnpm, génération du client Prisma).
- Démarrage : `node --max-old-space-size=4096 dist/index.js`, port 3001.
- Healthcheck Railway : `/health`. Redémarrage en cas d'échec (`ON_FAILURE`).
- Au démarrage en production, l'API préchauffe son cache Redis (voir [API](API#cache-redis)).

Variables lues par le code : `DATABASE_URL`, `REDIS_URL`, `NODE_ENV=production`, `PORT`, `HOST`, `LOG_LEVEL`, `API_URL`, `CORS_ORIGIN` (origines autorisées, séparées par des virgules), `CLAIR_INTERNAL_SECRET`, `FEEDBACK_DISCORD_WEBHOOK_URL`, `PUBLIC_APP_URL`.

`apps/api/railway.toml` décrit ce déploiement mais n'est pas lu par Railway : la configuration fait foi dans le tableau de bord.

### Ingestion : Railway

Les deux services sont construits depuis `services/ingestion/Dockerfile`, seul à installer `poppler-utils` (`pdftotext`), indispensable pour lire les comptes rendus de commission de l'Assemblée. Le conteneur tourne avec `TZ=Europe/Paris`, mais les crons Railway s'expriment en UTC.

| Service | Cron (UTC) | Commande |
|---|---|---|
| Ingestion nightly | `0 3 * * *` : 5 h à Paris en heure d'été, 4 h en heure d'hiver | `node --max-old-space-size=6144 services/ingestion/dist/cli.js smart-sync --all` (le `CMD` du Dockerfile) |
| Ingestion intraday | `0 6-21/2 * * *` : de 8 h à 22 h à Paris en heure d'été | `node services/ingestion/dist/cli.js sync-intraday` |

Politique de redémarrage : `ON_FAILURE`. Le batch nocturne ne sort en erreur que si toutes ses sources ont échoué (voir [L'orchestrateur d'ingestion](L'orchestrateur-d'ingestion)).

Variables lues par le code de l'ingestion : `DATABASE_URL`, `LOG_LEVEL`, `NODE_ENV`, `MISTRAL_API_KEY`, `TAVILY_API_KEY`, `API_URL` et `CLAIR_INTERNAL_SECRET` (pour reconstruire le cache de la page d'accueil en fin de batch). Le service intraday n'utilise que `DATABASE_URL`, `LOG_LEVEL` et `NODE_ENV`.

`services/ingestion/railway.toml` et `railway.intraday.toml` recopient la configuration du tableau de bord pour la documenter ; Railway ne les lit pas.

### Base de données

- Les migrations ne sont **pas** appliquées automatiquement au déploiement. Elles s'appliquent avec `prisma migrate deploy`, lancé depuis `apps/api` avec le `DATABASE_URL` de production (voir [BDD Prisma](BDD-Prisma#migrations)).
- La base est mise à jour chaque nuit par le batch nocturne, et dans la journée par le batch intraday.

### CI : GitHub Actions

`.github/workflows/ci.yml`, sur chaque push et pull request vers `master` (ou `main`) :

1. **lint-and-test** : installation, génération du client Prisma, `pnpm lint`, `pnpm test`, couverture de l'API envoyée à Codecov sur les pull requests. Le `type-check` est désactivé (commentaire : erreurs préexistantes dans l'ingestion et le site).
2. **build** : démarre PostgreSQL 16 et Redis 7, applique le schéma par `prisma db push`, construit et lance l'API, puis construit tout le monorepo. Le build du site prérend `/sitemap.xml`, qui interroge l'API : c'est ce qui impose une API réelle pendant la CI.

La CI ne déploie rien.
