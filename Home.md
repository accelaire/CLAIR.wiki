## Démarrage rapide

```bash
# Services Docker requis
pnpm docker:up

# Base de données initialisée
pnpm db:generate
pnpm db:migrate

# Ingestion des données officiels
pnpm ingestion:sync
```

## Sources de données

| Source | Données | Format | Auth |
|--------|---------|--------|------|
| [Assemblée Nationale Open Data](https://data.assemblee-nationale.fr) | Députés, groupes, scrutins, votes, amendements, dossiers | ZIP/JSON | Aucune |
| [Sénat Open Data](https://data.senat.fr) | Sénateurs, groupes, scrutins, votes, amendements, dossiers (DOSLEG) | JSON API + HTML | Aucune |
| [HATVP](https://www.hatvp.fr/open-data) | Représentants d'intérêts, actions de lobbying, secteurs | CSV | Aucune |
| [DILA](https://echanges.dila.gouv.fr) | Comptes rendus intégraux des débats (interventions) | TAR/XML | Aucune |

## Stack technique

### Backend
- **Runtime** : Node.js 20+
- **Framework** : Fastify 4
- **ORM** : Prisma 5
- **Validation** : Zod
- **Recherche** : PostgreSQL natif (ILIKE + fuzzy Jaro-Winkler)
- **Queue** : BullMQ + Redis

### Frontend
- **Framework** : Next.js 14 (App Router)
- **UI** : Tailwind CSS + shadcn/ui
- **State** : Zustand
- **Data fetching** : TanStack Query 5
- **Analytics** : Plausible (respectueux RGPD)

### Infrastructure
- **Base de données** : PostgreSQL 16
- **Cache / Queues** : Redis 7
- **Monorepo** : pnpm workspaces + Turborepo
- **CI/CD** : GitHub Actions
- **Hébergement** : Railway


# Note de bas de page

Si vous voulez contribuer au développement ou à l'hébergement du site, n'hesitez pas à nous contacter contact@clair.vote