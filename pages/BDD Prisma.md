La base est une base **PostgreSQL** décrite par un seul fichier : [`apps/api/prisma/schema.prisma`](https://github.com/accelaire/CLAIR/blob/master/apps/api/prisma/schema.prisma). C'est la source de vérité ; cette page en donne une lecture d'ensemble. Les diagrammes sont sur la page [Schéma ERD](Schéma-ERD).

Le schéma compte **35 modèles**, soit 35 tables, plus 2 tables de jointure créées implicitement par Prisma. Il n'y a ni comptes utilisateurs, ni tables d'authentification.

### Conventions

- **Noms** : les modèles et champs Prisma sont en `camelCase` (`DossierLegislatif.dateDepot`) ; tables et colonnes SQL en `snake_case` (`dossiers_legislatifs.date_depot`), par `@map` et `@@map`.
- **Clés primaires** : UUID stocké en `text` (`@default(uuid())`), sauf `cible_types` et `action_descriptions` (entier auto-incrémenté), `secteurs` (slug) et `intervention_scrutin` (clé composée).
- **Pas d'enum SQL** : les valeurs fermées (`chambre`, `position`, `sort`, `type`…) sont des `text` validés par le code ; les valeurs admises sont listées en commentaire dans le schéma.
- **Chambre** : `chambre` vaut `'assemblee'` ou `'senat'` sur toutes les tables qui la portent.
- **Législature** : 15, 16 ou 17 pour l'Assemblée. Pour le Sénat, qui n'a pas de législature, la colonne vaut `NULL` sur `scrutins`, `groupes_politiques` et `mandats_parlementaires` (la période est portée par `session` ou `mandature`), et `0` sur `dossiers_legislatifs` et `amendements`, où elle est obligatoire.
- **Données brutes** : `source_data` (JSON) conserve l'enregistrement reçu de la source sur `parlementaires`, `mandats_parlementaires`, `dossiers_legislatifs`, `scrutins` et `lobbyistes`.
- **Empreintes** : `scrutins.source_hash` et `amendements.source_hash` résument ce que la synchronisation écrit ; une ligne dont l'empreinte n'a pas changé n'est pas réécrite. `ia_content_hash` joue le même rôle pour l'IA (voir [Enrichissement IA](Enrichissement-IA)).

### Points de modélisation à connaître

**Une personne, plusieurs mandats.** Il n'y a pas de table « députés » ni « sénateurs » : `parlementaires` contient des **personnes**, et `mandats_parlementaires` leurs **sièges** (une ligne par législature à l'Assemblée, par mandature au Sénat). Une personne peut avoir été députée puis sénatrice.

**Le groupe politique appartient au mandat, pas à la personne.** Le groupe, la circonscription et la série sénatoriale d'une période sont sur `mandats_parlementaires`. `parlementaires.groupe_id` ne porte que le groupe **actuel** : l'utiliser pour un vote passé l'attribuerait au mauvais groupe. Pour situer un vote, prendre le mandat de la même législature que le scrutin (Assemblée) ou dont la période contient sa date (Sénat).

**Deux tables de mandats distinctes.** `mandats_parlementaires` = le siège de parlementaire. `mandats` = les fonctions dans des organes (commission, délégation, groupe d'études, gouvernement…), avec la qualité (membre, président, rapporteur…).

**Groupes politiques.** À l'Assemblée, un groupe a une ligne par législature. Au Sénat, une ligne par sigle, valable dans le temps (`legislature` à `NULL`). `nom` contient le **sigle tel que la source le code**, figé à travers les renommages (`UMP` pour Les Républicains au Sénat) : c'est une clé de rapprochement, pas un libellé. Le libellé d'usage est `nom_court` ; l'API renvoie `nom_court` à la place de `nom` quand il existe.

**Statistiques pré-calculées.** Calculées par le batch nocturne, jamais par l'API :

- `parlementaires.stats_*` : mandat en cours (sert aux listes et classements) ;
- `parlementaires.stats_carriere_*` : tous mandats cumulés ;
- `mandats_parlementaires.stats_*` : par mandat ;
- `groupes_politiques.stats_*`, `groupes_alliances`, `groupes_thematiques` : par groupe.

**Scrutins et amendements.** Un scrutin peut porter sur plusieurs amendements et un amendement sur plusieurs scrutins : table implicite `_AmendementToScrutin` (`A` = amendement, `B` = scrutin). Les cosignataires sont dans `_AmendementCosignataires` (`A` = amendement, `B` = parlementaire). `numero` n'identifie un scrutin qu'avec `chambre` et `session` (contrainte unique `numero, chambre, session`).

**Interventions.** `interventions` contient les prises de parole en séance (`reunion_id` à `NULL`) et en commission (`reunion_id` renseigné). `parlementaire_id` est vide pour les orateurs non parlementaires (ministres…), dont le nom reste dans `orateur_nom`. `intervention_scrutin` relie une prise de parole au scrutin qu'elle précède, avec la méthode du rattachement dans `via` (`amendement`, `article` ou `fenetre`).

**Sujets.** Un sujet regroupe les dossiers de l'Assemblée et du Sénat qui portent sur le même texte (`dossiers_legislatifs.sujet_id`).

### Catalogue des tables

Volumétrie mesurée en production le **25 septembre 2026**.

#### Parlementaires et groupes

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `Parlementaire` | `parlementaires` | 2 134 | Personnes ayant siégé : 1 168 à l'Assemblée (dont 577 en exercice), 966 au Sénat (dont 348 en exercice). Identité, stats pré-calculées, fiche IA. |
| `MandatParlementaire` | `mandats_parlementaires` | 3 379 | Sièges : AN 15e (659), 16e (618), 17e (607) ; Sénat, mandatures 1998 à 2023 |
| `GroupePolitique` | `groupes_politiques` | 45 | Groupes de l'Assemblée, une ligne par législature (13 en 15e, 11 en 16e, 12 en 17e), et du Sénat (9) |
| `Circonscription` | `circonscriptions` | 686 | 577 circonscriptions législatives, 109 sénatoriales |
| `Mandat` | `mandats` | 46 594 | Fonctions dans les organes |
| `GroupeAlliance` | `groupes_alliances` | 470 | Taux d'accord entre deux groupes |
| `GroupeThematique` | `groupes_thematiques` | 720 | Position moyenne d'un groupe par thème |
| `DeclarationHATVP` | `declarations_hatvp` | 4 894 | Déclarations d'intérêts et de patrimoine (liens vers la HATVP) |

#### Travail législatif

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `DossierLegislatif` | `dossiers_legislatifs` | 21 223 | Dossiers : AN 15e (4 980), 16e (2 794), 17e (2 952), Sénat (10 497) |
| `Scrutin` | `scrutins` | 21 731 | Scrutins publics, voir la couverture ci-dessous |
| `Vote` | `votes` | 3 867 564 | Vote nominatif d'un parlementaire à un scrutin (`pour`, `contre`, `abstention`, `absent`) |
| `Amendement` | `amendements` | 191 545 | Amendements : AN 17e (124 727), Sénat (66 818) |
| (implicite) | `_AmendementToScrutin` | 7 766 | Liens scrutin ↔ amendement |
| (implicite) | `_AmendementCosignataires` | 3 261 786 | Cosignatures |
| `Intervention` | `interventions` | 1 417 211 | Prises de parole, voir la couverture ci-dessous |
| `InterventionScrutin` | `intervention_scrutin` | 345 962 | Liens prise de parole → scrutin |
| `TexteArticle` | `textes_articles` | 4 898 | Texte d'un article dans une version donnée d'un texte (AN) |
| `Sujet` | `sujets` | 1 749 | Regroupements de dossiers AN + Sénat, résumés IA |
| `SujetLien` | `sujet_liens` | 4 406 | Liens sortants d'un sujet : documents officiels, vie-publique.fr, Wikipédia |

#### Commissions et agenda

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `Commission` | `commissions` | 3 017 | Commissions et autres organes, AN et Sénat |
| `Reunion` | `reunions` | 8 634 | Réunions de commission et séances publiques |
| `ReunionParticipant` | `reunion_participants` | 151 050 | Présence d'un parlementaire à une réunion |
| `AvisCommission` | `avis_commission` | 3 296 | Avis rendu par une commission sur un amendement avant la séance (AN) |
| `DossierCommission` | `dossier_commissions` | 12 788 | Commission saisie d'un dossier, au fond ou pour avis |
| `EvenementInstitutionnel` | `evenements_institutionnels` | 18 | Repères de l'agenda saisis à la main (élections, sessions, suspensions, budget) |

#### Lobbying (HATVP)

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `Lobbyiste` | `lobbyistes` | 4 093 | Représentants d'intérêts |
| `ActionLobby` | `actions_lobby` | 101 813 | Actions déclarées |
| `Secteur` | `secteurs` | 143 | Secteurs d'activité |
| `LobbyisteSecteur` | `lobbyistes_secteurs` | 18 837 | Pivot lobbyiste ↔ secteur |
| `ActionSecteur` | `actions_secteurs` | 183 204 | Pivot action ↔ secteur |
| `CibleType` | `cible_types` | 2 022 | Libellés normalisés des cibles d'action |
| `ActionDescription` | `action_descriptions` | 98 236 | Textes normalisés des descriptions d'action |

#### Élections

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `CandidatureListe` | `candidatures_listes` | 483 | Unité de vote aux sénatoriales 2026 : une liste (proportionnel) ou un binôme (majoritaire) |
| `Candidature` | `candidatures` | 1 936 | Candidats, rattachés à une personne connue quand l'identification est sûre |

#### Technique

| Modèle | Table | Lignes | Contenu |
|---|---|---:|---|
| `SourceState` | `source_states` | 23 | État de fraîcheur de chaque source |
| `SyncLog` | `sync_logs` | 4 350 | Journal des synchronisations |
| `Feedback` | `feedbacks` | 17 | Retours anonymes envoyés depuis le site |

### Couverture

| Données | Périmètre en base |
|---|---|
| Scrutins de l'Assemblée | 15e législature (4 417, du 4 juillet 2017 au 24 février 2022), 16e (4 105, du 11 juillet 2022 au 7 juin 2024), 17e (8 434, depuis le 8 octobre 2024) |
| Scrutins du Sénat | 4 775, depuis le 4 octobre 2006 |
| Interventions en séance | Assemblée : 1 003 834 depuis juin 2017 ; Sénat : 306 946 depuis janvier 2017 |
| Interventions en commission | Assemblée : 106 431 depuis juillet 2024 |
| Amendements | Assemblée : 17e législature (déposés depuis septembre 2024) ; Sénat : déposés depuis janvier 2023 |

### Migrations

- Les migrations sont dans `apps/api/prisma/migrations/` (34 au 25 septembre 2026).
- **Production** : les migrations s'appliquent avec `prisma migrate deploy` (depuis `apps/api`, avec le `DATABASE_URL` de production). Elles ne sont **pas** jouées automatiquement au déploiement : l'image de l'API démarre directement le serveur.
- **Base neuve** (développement local, CI) : l'historique n'est pas rejouable depuis une base vide, la migration `20260313_add_sujets` référençant une table créée par une migration ultérieure. Le schéma s'applique avec `pnpm db:push` (en CI : `prisma db push --skip-generate`).
- **Créer une migration** : `prisma migrate dev` échoue pour la même raison (sa base fantôme rejoue l'historique). Le SQL se génère sans base de données, en comparant l'ancienne version du schéma à la nouvelle, puis se relit et se range dans `apps/api/prisma/migrations/<AAAAMMJJHHMMSS>_<nom>/migration.sql` :

  ```bash
  cd apps/api
  git show origin/master:apps/api/prisma/schema.prisma > /tmp/schema-avant.prisma
  npx prisma migrate diff --from-schema-datamodel /tmp/schema-avant.prisma --to-schema-datamodel prisma/schema.prisma --script
  ```
- Toute modification du schéma destinée à la production doit être accompagnée de son fichier de migration.
