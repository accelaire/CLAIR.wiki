
# Sources

| Source | Données | Format | Auth |
|--------|---------|--------|------|
| [Assemblée Nationale Open Data](https://data.assemblee-nationale.fr) | Députés, groupes, scrutins, votes, amendements, dossiers | ZIP/JSON | Aucune |
| [Sénat Open Data](https://data.senat.fr) | Sénateurs, groupes, scrutins, votes, amendements, dossiers (DOSLEG) | JSON API + HTML | Aucune |
| [HATVP](https://www.hatvp.fr/open-data) | Représentants d'intérêts, actions de lobbying, secteurs | CSV | Aucune |
| [DILA](https://echanges.dila.gouv.fr) | Comptes rendus intégraux des débats (interventions) | TAR/XML | Aucune |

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

Le projet utilise trois sources principales :

1. **Assemblée Nationale Open Data** (`data.assemblee-nationale.fr`)
   - Députés, groupes politiques, scrutins, amendements
   - Format : ZIP contenant des fichiers JSON
   - Pas de clé API nécessaire

2. **DILA** (`echanges.dila.gouv.fr`)
   - Comptes rendus intégraux des débats (interventions)
   - Format : Archives TAR contenant des fichiers XML
   - Pas de clé API nécessaire

3. **HATVP** (`hatvp.fr`)
   - Registre des lobbyistes et leurs actions
   - Format : Scraping ou CSV


# Commandes CLI

## TLDR

```bash
pnpm ingestion:sync -- [chambre] [type] [options]
```

Le CLI `sync` repose sur deux axes composables :

1. **Chambre** (optionnel) : `--an` ou `--se` — sans filtre, les deux chambres sont synchronisées
2. **Type de données** : `-p`, `-s`, `--in`, `--am`, `--do`, `--lo`, `-g`

## `sync` — Options de synchronisation

#### Filtres de chambre

| Option | Alias long | Description |
|--------|------------|-------------|
| `--an` | `--assemblee-nationale` | Assemblée Nationale uniquement |
| `--se` | `--senat` | Sénat uniquement |

#### Types de données

| Option | Alias long | Description |
|--------|------------|-------------|
| `-p` | `--parlementaires` | Députés + sénateurs |
| `-g` | `--groupes` | Groupes politiques |
| `-s` | `--scrutins` | Scrutins (votes) |
| `--in` | `--interventions` | Interventions en séance |
| `--am` | `--amendements` | Amendements |
| `--do` | `--dossiers` | Dossiers législatifs |
| `--lo` | `--lobbyistes` | Lobbyistes + actions (HATVP) |

#### Modificateurs

| Option | Description |
|--------|-------------|
| `-f, --full` | Synchronisation complète (backfill) |
| `-l, --limit <n>` | Limiter le nombre d'éléments |
| `-c, --circonscriptions` | Inclure les circonscriptions (avec `-p --an`) |
| `--no-actions` | Ne pas synchroniser les actions de lobbying (avec `--lo`) |
| `--ameli` | Mode AMELI legacy pour amendements Sénat (avec `--se --am`) |
| `--texte-ids <ids>` | IDs texte AMELI (séparés par des virgules, avec `--se --am`) |
| `--dry-run` | Mode simulation |

#### Opérations de liaison

| Option | Description |
|--------|-------------|
| `--link --in` | Lier les interventions aux scrutins (par seanceRef ou date) |
| `--link --am` | Lier les scrutins aux amendements (par parsing du titre) |
| `--enrich --am` | Enrichir les scrutins par scraping HTML (filtrer avec `--an`/`--se`) |
| `--reset` | Réinitialiser les liens existants avant de re-lier |

### Tableau des combinaisons `sync`

| Commande                | Action                                 |
| ----------------------- | -------------------------------------- |
|                         | Sync incrémental (députés + sénateurs) |
| `-- -p`                 | Parlementaires (députés + sénateurs)   |
| `-- --an -p`            | Députés uniquement                     |
| `-- --se -p`            | Sénateurs uniquement                   |
| `-- --an -p -c`         | Députés + circonscriptions             |
| `-- -s`                 | Scrutins AN + Sénat                    |
| `-- --an -s`            | Scrutins AN uniquement                 |
| `-- --se -s`            | Scrutins Sénat uniquement              |
| `-- --in`               | Interventions AN + Sénat               |
| `-- --an --in`          | Interventions AN uniquement (DILA)     |
| `-- --se --in`          | Interventions Sénat uniquement         |
| `-- --am`               | Amendements AN + Sénat                 |
| `-- --an --am`          | Amendements AN uniquement              |
| `-- --se --am`          | Amendements Sénat (CSV senat.fr)       |
| `-- --se --am --ameli`  | Amendements Sénat legacy (AMELI)       |
| `-- --do`               | Dossiers législatifs AN + Sénat        |
| `-- --an --do`          | Dossiers AN uniquement                 |
| `-- --se --do`          | Dossiers Sénat uniquement (DOSLEG)     |
| `-- --lo`               | Lobbyistes + actions (HATVP)           |
| `-- --lo --no-actions`  | Lobbyistes sans actions                |
| `-- --link --in`        | Lier interventions ↔ scrutins          |
| `-- --link --am`        | Lier scrutins ↔ amendements            |
| `-- --enrich --am`      | Enrichir amendements (AN + Sénat)      |
| `-- --an --enrich --am` | Enrichir amendements AN uniquement     |
| `-- --se --enrich --am` | Enrichir amendements Sénat uniquement  |

> Tous les types acceptent `-l <n>` pour limiter le nombre d'éléments (ex : `-- -s -l 50`).

### `smart-sync` — Synchronisation intelligente

Ne synchronise que les sources ayant changé depuis la dernière exécution.

| Option | Alias long | Description |
|--------|------------|-------------|
| `-a` | `--all` | Synchroniser tout dans le bon ordre |
| `-f` | `--force` | Forcer même si pas de changement |
| `-s` | `--scrutins` | Inclure les scrutins (AN + Sénat) |
| `--am` | `--amendements` | Inclure les amendements (AN + Sénat) |
| `--do` | `--dossiers` | Inclure les dossiers législatifs |
| `--in` | `--interventions` | Inclure les interventions |
| `--lo` | `--lobbying` | Inclure les lobbyistes |
| `-l` | `--limit <n>` | Limite globale pour tous les types |
| | `--sources <s>` | Sources spécifiques (séparées par virgules) |

```bash
pnpm ingestion:smart-sync -- -a            # Tout, delta uniquement
pnpm ingestion:smart-sync -- -s --am       # Scrutins + amendements
pnpm ingestion:smart-sync -- -a -l 100     # Tout, limité à 100 par type
pnpm ingestion:smart-sync -- -a -f         # Tout, forcer le sync
```


### Vérification des données

```bash
# Compter les parlementaires
docker exec clair-postgres psql -U clair -d clair -c "
  SELECT chambre, COUNT(*) FROM parlementaires GROUP BY chambre;
"

# Compter les scrutins
docker exec clair-postgres psql -U clair -d clair -c "
  SELECT chambre, COUNT(*) FROM scrutins GROUP BY chambre;
"

# Compter les lobbyistes
docker exec clair-postgres psql -U clair -d clair -c "
  SELECT type, COUNT(*) FROM lobbyistes GROUP BY type ORDER BY COUNT(*) DESC;
"
```

# Planification (Scheduling)

### Option 1 : Cron système

```cron
# /etc/cron.d/clair-ingestion

# Sync quotidien des parlementaires (6h00)
0 6 * * * cd /path/to/clair && pnpm ingestion:sync -- -p >> /var/log/clair/sync.log 2>&1

# Sync des scrutins (toutes les 4h)
0 */4 * * * cd /path/to/clair && pnpm ingestion:sync -- -s -l 10 >> /var/log/clair/scrutins.log 2>&1

# Sync lobbying (hebdomadaire, dimanche 3h00)
0 3 * * 0 cd /path/to/clair && pnpm ingestion:sync -- --lo >> /var/log/clair/lobbying.log 2>&1

# Réindexation Meilisearch (après chaque sync)
30 6 * * * curl -X POST http://localhost:3001/api/v1/search/reindex
```

### Option 2 : Systemd timers

```ini
# /etc/systemd/system/clair-sync.service
[Unit]
Description=CLAIR Data Sync

[Service]
Type=oneshot
WorkingDirectory=/path/to/clair
ExecStart=/usr/bin/pnpm ingestion:sync
User=clair

# /etc/systemd/system/clair-sync.timer
[Unit]
Description=Run CLAIR sync daily

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable clair-sync.timer
sudo systemctl start clair-sync.timer
```

### Option 3 : GitHub Actions (CI/CD)

```yaml
# .github/workflows/sync.yml
name: Data Sync

on:
  schedule:
    - cron: '0 6 * * *'  # Tous les jours à 6h UTC
  workflow_dispatch:      # Déclenchement manuel

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: pnpm install
      - run: pnpm ingestion:sync
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
```
