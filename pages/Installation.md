## Prérequis

- **Node.js** >= 20.0.0
- **pnpm** >= 8.0.0
- **Docker** & Docker Compose

### Installation

```bash
# Cloner le repo
git clone https://github.com/accelaire/CLAIR.git
cd CLAIR

# Installer les dépendances
pnpm install

# Copier les variables d'environnement
cp .env.example .env

# Démarrer les services Docker (PostgreSQL, Redis)
pnpm docker:up

# Générer le client Prisma
pnpm db:generate

# Appliquer les migrations
pnpm db:migrate

# (Optionnel) Seed la base avec des données de test
pnpm db:seed

# Lancer en mode développement
pnpm dev
```

> **Note** : Le `pnpm dev` lance simultanément le frontend (port 3000) et l'API (port 3001) via Turborepo.

### Alimenter la base en données réelles

Pour avoir des données en local, lancer une synchronisation après l'installation :

```bash
# Build du service ingestion (nécessaire avant toute sync locale)
pnpm --filter @clair/ingestion build

# Sync incrémental de toutes les sources
pnpm ingestion:smart-sync -- --all
```

### URLs de développement

| Service | URL |
|---------|-----|
| Frontend Web | http://localhost:3000 |
| API | http://localhost:3001 |
| API Docs (Swagger) | http://localhost:3001/docs |
| Prisma Studio | `pnpm db:studio` |
