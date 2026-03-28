# CLAIR — Wiki

CLAIR est une plateforme open data sur le Parlement français : parlementaires, scrutins, dossiers législatifs, lobbying.

## Démarrage rapide

```bash
git clone https://github.com/accelaire/CLAIR.git && cd CLAIR
pnpm install && cp .env.example .env
pnpm docker:up
pnpm db:generate && pnpm db:migrate
pnpm dev                        # frontend :3000 + API :3001
```

Pour avoir des données réelles en local :

```bash
pnpm --filter @clair/ingestion build
pnpm ingestion:smart-sync -- --all
```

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