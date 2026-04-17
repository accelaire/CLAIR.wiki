CLAIR est une plateforme open data sur le Parlement français : parlementaires, scrutins, dossiers législatifs, lobbying. Pour des informations plus général, se référer au [README](https://github.com/accelaire/CLAIR/blob/master/README.md) du project principal

### Architecture

C'est un monorepo pnpm géré par [Turborepo](https://turbo.build/repo) avec trois workspaces principaux :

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

### Route principales

| Route          | Description                       |
| -------------- | --------------------------------- |
| `/deputes`     | Liste et fiches des 577 députés   |
| `/senateurs`   | Liste et fiches des 348 sénateurs |
| `/scrutins`    | Votes parlementaires (AN + Sénat) |
| `/dossiers`    | Dossiers législatifs              |
| `/groupes`     | Groupes politiques et alliances   |
| `/lobbying`    | Représentants d'intérêts (HATVP)  |
| `/recherche`   | Recherche globale                 |
| `/explorateur` | Explorateur de données            |
| `/comprendre`  | Contenus pédagogiques             |
| `/guide`       | Guides utilisateur                |
