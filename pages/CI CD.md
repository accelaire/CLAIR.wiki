# Configuration & Tests

## Variables d'environnement

Copier `.env.example` en `.env` à la racine du projet. Les valeurs par défaut fonctionnent pour un environnement de développement local.

| Variable | Description | Défaut (dev) |
|----------|-------------|--------------|
| `DATABASE_URL` | URL PostgreSQL | `postgresql://clair:clair_dev@localhost:5432/clair` |
| `REDIS_URL` | URL Redis | `redis://localhost:6379` |
| `ASSEMBLEE_NATIONALE_LEGISLATURE` | Numéro de la législature | `17` |
| `SENAT_SESSION_START` / `SENAT_SESSION_END` | Plage de sessions Sénat | `2024` / `2026` |
| `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` | Domaine Plausible Analytics | — |
| `LOG_LEVEL` | Niveau de log (Pino) | `debug` |

## Tests

Le projet utilise [Vitest](https://vitest.dev/) pour les tests unitaires et d'intégration, et [Playwright](https://playwright.dev/) pour les tests E2E.

### Lancer les tests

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

## Qualité des données

Le pipeline d'ingestion intègre un système de validation à 3 niveaux :

1. **Invariants** (tolérance zéro) : votes orphelins, scrutins sans votes, doublons, parlementaires sans groupe
2. **Seuils quantitatifs** : nombre minimum d'entités, taux de liaison attendus (AN 88%, Sénat 97%, dossiers 60%)
3. **Intégrité multi-amendements** : vérification croisée entre titres de scrutins et amendements liés

```bash
# Lancer les checks de qualité (après toute modification du pipeline)
pnpm --filter @clair/ingestion test
pnpm --filter @clair/ingestion check-quality
```

> **Règle** : après toute modification du code d'ingestion, d'enrichissement ou de linking, toujours valider avec ces deux commandes avant de merger.
