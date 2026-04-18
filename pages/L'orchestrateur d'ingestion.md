Le pipeline d'ingestion est une CLI Node.js (`services/ingestion/src/cli.ts`) qui orchestre l'extraction, la transformation et le chargement des données parlementaires (ETL). Il n'y a pas de queue de messages : l'exécution est directe, avec contrôle de concurrence via `p-limit`.

En production, un CRON Railway déclenche la commande `smart-sync --all` tous les jours à 5h du matin.

### Smart sync

Le mécanisme central est le **smart sync** : avant de télécharger une source, il vérifie les en-têtes HTTP `ETag` / `Last-Modified` pour déterminer si la source a changé depuis la dernière synchronisation. Si ce n'est pas le cas, la source est ignorée. Cela évite de retraiter des données inchangées et réduit la charge sur les APIs publiques.

L'état de chaque source est tracé en base dans les tables `SourceState` et `SyncLog`.

### Chaîne de traitement

```
┌────────────────────────────────────────────────────────────────┐
│                CRON Railway (05h00 quotidien)                  │
│              smart-sync --all                                  │
└────────────────────────────┬───────────────────────────────────┘
                             │
                             v
┌────────────────────────────────────────────────────────────────┐
│                    SMART SYNC (cli.ts)                         │
│  Vérifie ETag/Last-Modified -> skip si source inchangée        │
│                                                                │
│  Ordre : parlementaires -> scrutins -> amendements             │
│          -> dossiers -> interventions -> lobbying              │
└────────────────────────────┬───────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              v              v              v
        Assemblée          DILA           HATVP
      Nationale +         (XML)           (CSV)
        Sénat (JSON)
              │              │              │
              └──────────────┴──────────────┘
                             │
                             v
┌────────────────────────────────────────────────────────────────┐
│               WORKERS SPÉCIALISÉS (modules TS)                 │
│  sync.ts          : extract + transform + upsert DB            │
│  stats-calculator : présence, loyauté, alliances (SQL)         │
│  ia-enrichment    : résumés Mistral (scrutins, dossiers,       │
│                     sujets, parlementaires)                    │
│  sujet-generator  : cross-référence AN <-> Sénat (Union-Find)  │
└────────────────────────────┬───────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              v                             v
        PostgreSQL                        Redis
      (données + stats)                  (cache API)
```

### Workers principaux

- **sync.ts** : téléchargement, transformation et upsert en base. Traite les données par lots avec `p-limit` pour contrôler la concurrence et éviter les OOM.
- **stats-calculator.ts** : pré-calcule les métriques (taux de présence, loyauté au groupe, alliances, positions thématiques) via des requêtes SQL optimisées.
- **ia-enrichment.ts** : génère des résumés accessibles via Mistral Small. Utilise un hash de contenu pour ne régénérer que les entités dont les données source ont changé. Voir [Enrichissement IA](Enrichissement-IA).
- **sujet-generator.ts** : regroupe les dossiers AN et Sénat en sujets transversaux par algorithme Union-Find sur les titres et références de textes.

### Linking

Après le sync brut, des passes de liaison rattachent les entités entre elles :
- amendements <-> scrutins (scraping HTML + matching textuel)
- scrutins <-> dossiers (matching titre, TF-IDF, texte_numero, loi_titre)
- interventions <-> scrutins (seanceRef + date)

### Tests et qualité

```bash
# Tests unitaires (parsers, transformers, data-quality config)
pnpm --filter @clair/ingestion test

# Vérification de l'intégrité des données en base (invariants + seuils)
pnpm --filter @clair/ingestion check-quality

# Détection d'inversions dans les résumés IA
pnpm --filter @clair/ingestion tsx src/cli.ts check-ia-quality
```

Après toute modification du code d'ingestion ou d'enrichissement, ces trois commandes doivent passer avant de merger.
