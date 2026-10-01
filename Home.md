CLAIR (Citoyen Libre, Analyse, Information, République) est une plateforme open source de transparence sur le Parlement français : parlementaires, scrutins, dossiers législatifs, débats, commissions, lobbying. Le code est publié sous licence **AGPL-3.0**.

| | |
|---|---|
| Site | [clair.vote](https://clair.vote) |
| API publique | [api.clair.vote](https://api.clair.vote/docs) (documentation Swagger) |
| Code | [github.com/accelaire/CLAIR](https://github.com/accelaire/CLAIR) |
| Présentation générale | [README](https://github.com/accelaire/CLAIR/blob/master/README.md) |
| Contribuer | [CONTRIBUTING](https://github.com/accelaire/CLAIR/blob/master/CONTRIBUTING.md) |

### Pages de ce wiki

| Page | Contenu |
|---|---|
| [Stack](Stack) | Technologies et versions |
| [Démarrage local](Démarrage-local) | Installer et faire tourner le projet sur sa machine |
| [Source des données](Source-des-données) | Toutes les sources ingérées, leur format, leur fréquence |
| [L'orchestrateur d'ingestion](L'orchestrateur-d'ingestion) | Déroulé exact du batch nocturne et du batch intraday |
| [Commandes CLI](Commandes-CLI) | Scripts pnpm et commandes de la CLI d'ingestion |
| [Qualité des données](Qualité-des-données) | Les contrôles automatiques et leurs seuils |
| [Enrichissement IA](Enrichissement-IA) | Ce qui est généré par Mistral, comment, et comment c'est contrôlé |
| [BDD Prisma](BDD-Prisma) | Modèle de données, conventions, volumétrie, migrations |
| [Schéma ERD](Schéma-ERD) | Diagrammes entité-relation de la base |
| [API](API) | Routes, accès, limites de débit, cache |
| [Deploiment](Deploiment) | Hébergement de production (Vercel, Railway) |

### Architecture

Monorepo pnpm géré par [Turborepo](https://turbo.build/repo). Trois workspaces portent le code ; les deux paquets de `packages/` sont aujourd'hui des coquilles vides.

```
CLAIR/
├── apps/
│   ├── web/              # Frontend Next.js 14 (App Router), hébergé sur Vercel
│   └── api/              # API Fastify + Prisma, lecture seule, hébergée sur Railway
│       └── prisma/       # schema.prisma (source de vérité du modèle), migrations, seed
├── services/
│   └── ingestion/        # CLI d'ingestion : sources publiques → PostgreSQL,
│                         # liaisons, statistiques, enrichissement IA
├── packages/
│   ├── config/           # Vide (module.exports = {})
│   └── shared/           # Vide (export {})
├── scripts/              # Scripts ponctuels (audits, logos de groupes, géographie)
├── Dockerfile            # Image de l'API
├── docker-compose.yml    # PostgreSQL + Redis pour le développement local
└── .github/workflows/    # CI (lint, tests, build)
```

La plateforme n'a **ni comptes utilisateurs, ni authentification** : l'API est publique et en lecture seule. La seule écriture publique est l'envoi d'un retour anonyme (`POST /api/v1/feedback`).

### Pages du site

| Route | Contenu |
|---|---|
| `/` | Accueil |
| `/deputes`, `/deputes/[slug]`, `/deputes/comparer` | Députés : liste, fiche, comparateur |
| `/senateurs`, `/senateurs/[slug]`, `/senateurs/comparer` | Sénateurs : liste, fiche, comparateur |
| `/groupes`, `/groupes/[chambre]/[slug]` | Groupes politiques de l'Assemblée et du Sénat |
| `/scrutins`, `/scrutins/[numero]` | Scrutins publics des deux chambres |
| `/votes`, `/votes/[year]`, `/votes/[year]/[month]` | Archives des scrutins, par année et par mois |
| `/dossiers`, `/dossiers/[uid]` | Dossiers législatifs |
| `/sujets`, `/sujets/[slug]` | Sujets : regroupement des dossiers AN et Sénat portant sur le même texte |
| `/commissions`, `/commissions/[slug]` | Commissions et organes |
| `/agenda`, `/reunions/[uid]` | Agenda parlementaire, réunions et séances |
| `/lobbying`, `/lobbying/[id]`, `/lobbying/actions` | Représentants d'intérêts et actions déclarées (HATVP) |
| `/senatoriales-2026`, `/senatoriales-2026/[departement]`, `/senatoriales-2026/graphiques/[slug]` | Élections sénatoriales 2026 : bilan des sortants, candidats, résultats |
| `/classements` | Classements des parlementaires |
| `/explorateur` | Explorateur de données |
| `/recherche` | Recherche globale |
| `/comprendre/*` | Pages pédagogiques (Parlement, scrutin, dossier législatif, commissions, groupes, lobbying) |
| `/guide/*` | Guides d'usage |
| `/methodologie` | Méthodologie des statistiques et de l'IA |
| `/soutenir` | Dons (formulaire HelloAsso intégré) |
| `/a-propos`, `/contact`, `/cgu`, `/confidentialite`, `/mentions-legales` | Pages institutionnelles |
