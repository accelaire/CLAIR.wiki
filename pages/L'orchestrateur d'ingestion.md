Cette pipeline d'ingestion ETL (extract-transform-load) est orchestré par BullMQ.

La synchronisations des données repose sur un scheduler basé sur node-cron qui planifie des jobs à des heures stratégiques : 
- sync complet à 5h du matin
- scrutins à 12h et 19h en semaine
- lobbying le dimanche

### Scheduler

Le worker principal (`sync.ts`) implémente un mécanisme de "smart sync" qui vérifie la fraîcheur des sources via les en-têtes HTTP ETag/Last-Modified avant de télécharger les données, évitant ainsi de retraiter des données inchangées. 

### Workers

Les données sont traitées en lots avec contrôle de concurrence via p-limit pour éviter les surcharges, puis upsertées en base avec gestion des relations inter-entités (scrutins liés aux dossiers, amendements aux scrutins, etc.).

Après la synchronisation brute, des workers spécialisés prennent le relais. Le calculateur de stats pré-calcule les métriques de présence, loyauté et participation des parlementaire·ice·s via des requêtes SQL optimisées. 

L'enrichissement IA utilise Mistral pour générer des résumés accessibles des scrutins et dossiers, tandis qu'un générateur de sujets croise les données Assemblée-Sénat via un algorithme Union-Find pour regrouper les dossiers législatifs apparentés. L'ensemble des opérations est tracé dans des tables SourceState et SyncLog pour la traçabilité et le monitoring.

```
┌──────────────────────────────────────────────────────────────┐
│                    SCHEDULER (Cron)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │
│  │  Assemblée  │  │    DILA     │  │    HATVP    │          │
│  │   Daily     │  │   Daily     │  │   Weekly    │          │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘          │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│                    WORKERS (Bull Queue)                     │
│  ┌─────────────────┐ ┌─────────────────┐ ┌───────────────┐  │
│  │ Extract Worker  │ │Transform Worker │ │ Load Worker   │  │
│  │  (Fetch data)   │ │ (Clean, map)    │ │ (Upsert DB)   │  │
│  └────────┬────────┘ └────────┬────────┘ └───────┬───────┘  │
└───────────┼──────────────────┼───────────────────┼──────────┘
            │                  │                   │
            ▼                  ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA STORES                            │
│            ┌─────────────┐  ┌─────────────┐                 │
│            │  PostgreSQL │  │    Redis    │                 │
│            │  (Cleaned)  │  │   (Cache)   │                 │
│            └─────────────┘  └─────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

### Tests d'ingestion

Le projet utilise [Vitest](https://vitest.dev/) pour les tests unitaires et d'intégration, et [Playwright](https://playwright.dev/) pour les tests E2E.

```bash
# Tous les tests
pnpm test

# Tests d'un workspace spécifique
pnpm --filter @clair/api test
pnpm --filter @clair/ingestion test

# Tests en mode watch
pnpm --filter @clair/api test:watch

# Tests avec couverture
pnpm --filter @clair/api test -- --coverage

# Tests E2E
pnpm test:e2e
```
