
- [ ] 1. Donner notre hébergement
- [ ] 2. Script pour permettre le self-hosting
- [ ] 3. Msg, si vous voulez nous host, dites le nous que l'on vous affiche

# Frontend - Vercel

### Variables d'environnement Vercel

```
NEXT_PUBLIC_API_URL=https://api.clair.vote
NEXT_PUBLIC_HELLOASSO_ORG_SLUG=
NEXT_PUBLIC_HELLOASSO_FORM_SLUG=
```

### Configuration DNS (Dynadot)

1. Dans Vercel > Settings > Domains > Add `clair.vote`
2. Vercel donne les enregistrements DNS à configurer
3. Dans Dynadot > Manage Domain > DNS Settings :

```
Type    Name    Value
A       @       76.76.21.21
CNAME   www     cname.vercel-dns.com
```

# Backend - Railway

### Configuration de l'API

1. Dans les settings du service API :
   - **Root Directory** : `apps/api`
   - **Watch Paths** : `/apps/api/**`, `/packages/**`


```
NODE_ENV=production
PORT=3001
HOST=0.0.0.0

# Base de données (références Railway auto-remplies)
DATABASE_URL=${{Postgres.DATABASE_URL}}
REDIS_URL=${{Redis.REDIS_URL}}

# Sécurité
CORS_ORIGIN=https://clair.vote

# Sources de données
ASSEMBLEE_NATIONALE_BASE_URL=https://data.assemblee-nationale.fr
ASSEMBLEE_NATIONALE_LEGISLATURE=17
HATVP_BASE_URL=https://www.hatvp.fr
DILA_BASE_URL=https://echanges.dila.gouv.fr/OPENDATA/Debats/AN

# Logs
LOG_LEVEL=info
```

# Migrations Base de Données

Après le premier déploiement :

```bash
# Option 1 : Depuis votre machine locale
DATABASE_URL="postgresql://..." pnpm db:migrate:deploy

# Option 2 : Via Railway CLI
railway run pnpm db:migrate:deploy
```

Ou via l'interface Railway :
1. Service API > "Deploy" > "View Logs"
2. Vérifier que les migrations se sont bien exécutées

# Synchronisation des données

La base de données de production est mise à jour **tous les jours à 5h du matin** via un CRON Railway qui exécute :

```
node --max-old-space-size=6144 services/ingestion/dist/cli.js smart-sync --all
```

Le smart-sync détecte automatiquement les sources modifiées (ETag/Last-Modified), synchronise dans l'ordre optimal, effectue le linking entre entités, recalcule les statistiques et invalide le cache.