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
pnpm --filter @clair/ingestion build  # Build ingestion (requis avant toute sync locale)
```

### DB Prisma

```bash
pnpm db:generate      # Générer le client Prisma
pnpm db:push          # Synchroniser le schéma localement sans migration (dev)
pnpm db:migrate       # Appliquer les fichiers de migration (production uniquement)
pnpm db:seed          # Seed la base avec des données de test
pnpm db:studio        # Ouvrir Prisma Studio (interface visuelle)
```

> `db:push` est la commande recommandée en local. Les migrations du repo sont réservées à la production — voir [la note dans CONTRIBUTING.md](../CONTRIBUTING.md).

### Docker

```bash
pnpm docker:up        # Démarrer PostgreSQL, Redis
pnpm docker:down      # Arrêter les services
pnpm docker:logs      # Suivre les logs
```

---

### Ingestion — sync

Sync manuel avec filtres de chambre (`--an` pour AN, `--se` pour Sénat, aucun = les deux) :

```bash
pnpm ingestion:sync -- -p                    # Parlementaires (députés + sénateurs)
pnpm ingestion:sync -- --an -p               # Députés uniquement
pnpm ingestion:sync -- --se -p               # Sénateurs uniquement
pnpm ingestion:sync -- -g                    # Groupes politiques
pnpm ingestion:sync -- -s                    # Scrutins AN + Sénat
pnpm ingestion:sync -- --an -s               # Scrutins AN uniquement
pnpm ingestion:sync -- --in                  # Interventions AN + Sénat
pnpm ingestion:sync -- --am                  # Amendements AN + Sénat
pnpm ingestion:sync -- --an --am             # Amendements AN uniquement
pnpm ingestion:sync -- --do                  # Dossiers législatifs AN + Sénat
pnpm ingestion:sync -- --lo                  # Lobbyistes + actions (HATVP)
pnpm ingestion:sync -- --lo --no-actions     # Lobbyistes sans actions
pnpm ingestion:sync -- --de                  # Déclarations HATVP (intérêts & patrimoine)
pnpm ingestion:sync -- -s -l 50              # Limiter à 50 scrutins

# Enrichissement amendements (scraping HTML)
pnpm ingestion:sync -- --am --enrich         # AN + Sénat
pnpm ingestion:sync -- --an --am --enrich    # AN uniquement
pnpm ingestion:sync -- --se --am --enrich    # Sénat uniquement

# Linking amendements ↔ scrutins
pnpm ingestion:sync -- --am --link           # Lier amendements aux scrutins
pnpm ingestion:sync -- --am --link --reset   # Reset des liens existants puis re-link
pnpm ingestion:sync -- --in --link           # Lier interventions aux scrutins
```

### Ingestion — smart-sync

Synchronisation intelligente : ne sync que les sources modifiées depuis le dernier passage (via ETag/Last-Modified). Utilisé en production.

```bash
pnpm ingestion:smart-sync -- -a              # Tout synchroniser dans le bon ordre
pnpm ingestion:smart-sync -- -a --force      # Forcer même si source inchangée
pnpm ingestion:smart-sync -- -s              # Scrutins seulement
pnpm ingestion:smart-sync -- --am            # Amendements seulement
pnpm ingestion:smart-sync -- --do            # Dossiers seulement
pnpm ingestion:smart-sync -- --in            # Interventions seulement
pnpm ingestion:smart-sync -- --lo            # Lobbying seulement
pnpm ingestion:smart-sync -- -a -l 100       # Tout, limité à 100 par type
```

### Ingestion — backfill

```bash
pnpm ingestion:backfill                      # Backfill complet (historique)
```

---

### Enrichissement IA

Génère des résumés accessibles via Mistral Small. Voir l'article [Enrichissement IA](Enrichissement-IA) pour le détail du contenu généré.

```bash
# Cascade complète : scrutins → dossiers → sujets → groupe-amendements → parlementaires
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia

# Par entité
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia --scrutins
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia --dossiers
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia --sujets
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia --groupe-amendements
pnpm --filter @clair/ingestion tsx src/cli.ts enrich-ia --parlementaires

# Options
# -l 100     → limiter à 100 entités
# --dry-run  → simuler sans écrire
# --force    → regénérer même si inchangé
# -c 5       → 5 appels Mistral en parallèle
```

---

### Sujets parlementaires

```bash
pnpm --filter @clair/ingestion tsx src/cli.ts generate-sujets
pnpm --filter @clair/ingestion tsx src/cli.ts generate-sujets --reset    # Vider puis regénérer
pnpm --filter @clair/ingestion tsx src/cli.ts generate-sujets --dry-run  # Stats sans modifier la DB
```

---

### Linking — scrutins ↔ dossiers

Commandes de liaison avancées, utilisées ponctuellement ou après un backfill :

```bash
pnpm --filter @clair/ingestion tsx src/cli.ts link-scrutins-dossiers       # Matching par titre (AN)
pnpm --filter @clair/ingestion tsx src/cli.ts link-scrutins-tfidf          # TF-IDF cosine similarity
pnpm --filter @clair/ingestion tsx src/cli.ts link-by-texte-numero         # Via texte_numero partagé
pnpm --filter @clair/ingestion tsx src/cli.ts link-by-loi-titre            # Via titre de loi promulguée
pnpm --filter @clair/ingestion tsx src/cli.ts link-amendements-dossiers    # Propagation dossier_id → amendements
```

---

### Statistiques

```bash
pnpm ingestion:calculate-stats               # Tout recalculer (parlementaires + groupes)
pnpm ingestion:calculate-stats -- --parlementaires-only   # Stats parlementaires uniquement
pnpm ingestion:calculate-stats -- --groupes-only          # Stats groupes uniquement
pnpm ingestion:calculate-stats -- -c assemblee            # Chambre spécifique (assemblee|senat)
```

Calcule : taux de présence, loyauté au groupe, alliances entre groupes, positions thématiques (radar chart).

---

### Qualité des données

```bash
pnpm --filter @clair/ingestion check-quality                              # Invariants + seuils quantitatifs (exit 1 si KO)
pnpm --filter @clair/ingestion tsx src/cli.ts check-ia-quality            # Détection d'inversions dans les résumés IA
pnpm ingestion:status                                                      # Fraîcheur des sources (ETag, dernière sync)
```

### Qualité du code

```bash
pnpm lint             # Linter (ESLint)
pnpm lint:fix         # Fix automatique
pnpm type-check       # Vérification TypeScript
pnpm test             # Tests unitaires (Vitest)
pnpm test:e2e         # Tests E2E (Playwright)
pnpm format           # Formatage (Prettier)
```
