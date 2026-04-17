Le service d'ingestion de CLAIR est un pipeline CLI qui agrège les données parlementaires françaises depuis plusieurs sources gouvernementales officielles

### Origine

| Source | Données | Format |
|--------|---------|--------|
| [Assemblée Nationale Open Data](https://data.assemblee-nationale.fr) | Députés, groupes, scrutins, votes, amendements, dossiers | ZIP/JSON |
| [Sénat Open Data](https://data.senat.fr) | Sénateurs, groupes, scrutins, votes, amendements, dossiers (DOSLEG) | JSON API + HTML |
| [HATVP](https://www.hatvp.fr/open-data) | Représentants d'intérêts, actions de lobbying, secteurs | CSV |
| [DILA](https://echanges.dila.gouv.fr) | Comptes rendus intégraux des débats (interventions) | TAR/XML |
Chaque source utilise un client dédié capable de télécharger les fichiers (ZIP, JSON, CSV ou XML), de les parser et de les transformer en format Prisma pour l'insertion en base PostgreSQL.

### Qualité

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
