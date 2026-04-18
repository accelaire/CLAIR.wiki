### Backend

- **Runtime** : Node.js 20+
- **Framework** : Fastify 4
- **ORM** : Prisma 5
- **Validation** : Zod
- **Recherche** : PostgreSQL natif (ILIKE + fuzzy Jaro-Winkler)
- **IA** : Mistral AI (enrichissement des scrutins et dossiers)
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