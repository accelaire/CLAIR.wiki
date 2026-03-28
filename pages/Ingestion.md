# Ingestion des données

## Sources

| Source | Données | Format |
|--------|---------|--------|
| [Assemblée Nationale Open Data](https://data.assemblee-nationale.fr) | Députés, groupes, scrutins, votes, amendements, dossiers | ZIP/JSON |
| [Sénat Open Data](https://data.senat.fr) | Sénateurs, groupes, scrutins, votes, amendements, dossiers (DOSLEG) | JSON API + HTML |
| [HATVP](https://www.hatvp.fr/open-data) | Représentants d'intérêts, actions de lobbying, secteurs | CSV |
| [DILA](https://echanges.dila.gouv.fr) | Comptes rendus intégraux des débats (interventions) | TAR/XML |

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

## Pipeline

Le pipeline ETL est orchestré par BullMQ :

- **Extract** : téléchargement depuis les sources publiques (ETag/Last-Modified pour le delta)
- **Transform** : nettoyage, mapping, linking entre entités
- **Load** : upsert en base PostgreSQL + invalidation du cache Redis

## Planification (Scheduling)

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
