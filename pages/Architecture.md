# Architecture

Monorepo pnpm géré par [Turborepo](https://turbo.build/repo) avec trois workspaces principaux :

```
CLAIR/
├── apps/
│   ├── web/              # Frontend Next.js 14 (App Router)
│   └── api/              # Backend Fastify + Prisma
├── packages/
│   ├── shared/           # Types et utilitaires partagés
│   └── config/           # Configs ESLint, TypeScript
├── services/
│   └── ingestion/        # Pipeline d'ingestion des données
├── docs/                 # Documentation technique
└── .github/workflows/    # CI/CD
```

### apps/web — Frontend

Next.js 14 avec App Router. Pages principales :

| Route | Description |
|-------|-------------|
| `/deputes` | Liste et fiches des 577 députés |
| `/senateurs` | Liste et fiches des 348 sénateurs |
| `/scrutins` | Votes parlementaires (AN + Sénat) |
| `/dossiers` | Dossiers législatifs |
| `/groupes` | Groupes politiques et alliances |
| `/lobbying` | Représentants d'intérêts (HATVP) |
| `/recherche` | Recherche globale |
| `/explorateur` | Explorateur de données |
| `/comprendre` | Contenus pédagogiques |
| `/guide` | Guides utilisateur |

### apps/api — Backend

Fastify avec un module pattern : `src/modules/{feature}/` contenant controller, service et schema (Zod).

Plugins : Prisma, Redis, Meilisearch, Rate limiting.

### services/ingestion — Pipeline de données

CLI basée sur [Commander](https://github.com/tj/commander.js/) pour synchroniser les données depuis les sources publiques. Gère le téléchargement, la transformation, le linking entre entités et le calcul des statistiques.
