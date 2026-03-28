# Base de données (Prisma)

## Modèle de données

Le schéma Prisma utilise un modèle `Parlementaire` unifié pour les deux chambres, discriminé par le champ `chambre` (`assemblee` | `senat`).

### Entités principales

| Modèle | Description |
|--------|-------------|
| `Parlementaire` | Députés et sénateurs (unifié, avec stats pré-calculées) |
| `GroupePolitique` | Groupes parlementaires (AN et Sénat) |
| `GroupeAlliance` | Alliances de vote entre groupes |
| `Scrutin` | Votes parlementaires (scrutins publics) |
| `Vote` | Votes individuels par parlementaire |
| `DossierLegislatif` | Dossiers législatifs (projets/propositions de loi) |
| `Amendement` | Amendements (relation M:N avec Scrutin) |
| `Intervention` | Interventions en séance (débats) |
| `Lobbyiste` | Représentants d'intérêts (HATVP) |
| `ActionLobby` | Actions de lobbying déclarées |

### Stats pré-calculées

Le pipeline d'ingestion calcule automatiquement pour chaque parlementaire : taux de présence, loyauté au groupe, nombre d'interventions, d'amendements et de questions. Ces stats sont également agrégées au niveau des groupes politiques.
