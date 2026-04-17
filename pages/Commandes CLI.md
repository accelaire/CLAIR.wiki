# Commandes CLI

### Développement

```bash
pnpm dev              # Lancer tous les services en dev (web + api)
pnpm dev:web          # Frontend uniquement (port 3000)
pnpm dev:api          # Backend uniquement (port 3001)
```

### Build

```bash
pnpm build            # Build tous les packages
pnpm build:web        # Build frontend
pnpm build:api        # Build backend
```
### Base de données (Prisma)

```bash
pnpm db:generate      # Générer le client Prisma
pnpm db:migrate       # Appliquer les migrations
pnpm db:push          # Push le schema sans migration (dev rapide)
pnpm db:seed          # Seed la base avec des données de test
pnpm db:studio        # Ouvrir Prisma Studio (interface visuelle)
```
### Docker

```bash
pnpm docker:up        # Démarrer PostgreSQL, Redis
pnpm docker:down      # Arrêter les services
pnpm docker:logs      # Suivre les logs
```

### Ingestion des données

```bash
# Smart sync (utilisé en production — détection intelligente des changements)
pnpm ingestion:smart-sync -- --all          # Toutes les sources
pnpm ingestion:smart-sync -- --force        # Forcer même si source inchangée

# Sync manuel (filtres de chambre : --an pour AN, --se pour Sénat)
pnpm ingestion:sync -- -p                   # Parlementaires (députés + sénateurs)
pnpm ingestion:sync -- --an -p              # Députés uniquement
pnpm ingestion:sync -- --se -p              # Sénateurs uniquement
pnpm ingestion:sync -- -s                   # Scrutins AN + Sénat
pnpm ingestion:sync -- --an -s              # Scrutins AN uniquement
pnpm ingestion:sync -- --in                 # Interventions AN + Sénat
pnpm ingestion:sync -- --am                 # Amendements AN + Sénat
pnpm ingestion:sync -- --an --am            # Amendements AN uniquement
pnpm ingestion:sync -- --do                 # Dossiers législatifs AN + Sénat
pnpm ingestion:sync -- --lo                 # Lobbyistes + actions (HATVP)
pnpm ingestion:sync -- --lo --no-actions    # Lobbyistes sans actions
pnpm ingestion:sync -- -s -l 50             # Limiter à 50 scrutins

# Enrichissement et linking
pnpm ingestion:sync -- --am --enrich             # Enrichir amendements par scraping HTML
pnpm ingestion:sync -- --am --link               # Lier amendements aux scrutins
pnpm ingestion:sync -- --in --link               # Lier interventions aux scrutins

# Backfill complet (historique)
pnpm ingestion:backfill

# Statistiques
pnpm ingestion:calculate-stats              # Recalculer toutes les stats

# Diagnostic
pnpm ingestion:status                       # Vérifier la fraîcheur des sources
pnpm ingestion:schedule
```

### Qualité

```bash
pnpm lint             # Linter (ESLint)
pnpm lint:fix         # Fix automatique
pnpm type-check       # Vérification TypeScript
pnpm test             # Tests unitaires (Vitest)
pnpm test:e2e         # Tests E2E (Playwright)
pnpm format           # Formatage (Prettier)
```