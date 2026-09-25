Trois garde-fous vérifient la donnée. Ils sont à lancer après toute modification du code d'ingestion, de rattachement ou d'enrichissement, avant de fusionner :

```bash
pnpm --filter @clair/ingestion test                                    # tests unitaires (Vitest)
pnpm --filter @clair/ingestion check-quality                           # contrôles de la base
pnpm --filter @clair/ingestion exec tsx src/cli.ts check-ia-quality    # contrôles des résumés IA
```

Les deux `check-*` interrogent la base pointée par `DATABASE_URL` et sortent avec le code **1** en cas d'échec. Ne pas les faire passer dans un pipe (`| tail`, `| grep`) : le code de sortie serait celui de la dernière commande.

### `check-quality`

Code : `services/ingestion/src/checks/data-quality.ts`. Le contrôle réussit si **tous** les invariants et tous les seuils passent.

#### Invariants (valeur attendue : 0)

| Contrôle |
|---|
| Votes sans scrutin valide |
| Scrutins sans aucun vote |
| Doublons de scrutins (numéro + chambre + session) |
| Doublons d'amendements (uid) |
| Amendements en double sous une même clé canonique |
| Prises de parole du Sénat empilées sur un même rang de séance |
| Parlementaires actifs sans groupe |
| Liens scrutin → dossier entre chambres différentes |
| Liens scrutin → dossier entre législatures différentes (AN) |
| Liens scrutin ↔ amendement entre législatures différentes (AN) |
| Prises de parole rattachées au dossier d'une autre législature (AN) |
| Amendements rattachés au dossier d'une autre législature (AN) |
| Interventions dont la date contredit celle de leur séance |
| Scrutins du Sénat dont la date porte un décalage de fuseau |
| Résumés IA contredisant le statut du sujet |
| Événements à date imprécise dont le mois est passé |
| Candidatures sans nom |
| Circonscriptions aux listes de tailles inégales (art. L. 300 du code électoral) |
| Ruptures d'alternance femme-homme sur les listes (art. L. 300) |
| Binômes titulaire-suppléant de même sexe (art. L. 299) |
| Sortants déclarés par le fichier du ministère mais non rattachés à une personne |

#### Seuils (valeur minimale)

| Contrôle | Minimum |
|---|---|
| Parlementaires | 900 |
| Groupes politiques | 15 |
| Scrutins | 5 000 |
| Votes | 1 000 000 |
| Amendements | 150 000 |
| Interventions | 500 000 |
| Liens débat → scrutin (Assemblée) | 130 000 |
| Scrutins de l'Assemblée dont on montre le débat | 11 500 |
| Scrutins du Sénat dont on montre le débat | 700 |
| Explications de vote de l'Assemblée | 1 800 |
| Interventions rattachées à un amendement (Assemblée) | 40 000 |
| Lobbyistes | 3 500 |
| Actions de lobbying | 400 |
| Dossiers législatifs | 6 000 |
| Liens amendement ↔ scrutin | 4 000 |
| Taux de liaison scrutins → amendements, AN (scrutins de la législature courante dont le titre mentionne un amendement) | 80 % |
| Taux de liaison scrutins → amendements, Sénat (mêmes scrutins, sessions 2024 et suivantes) | 45 % |
| Taux de liaison scrutins → dossiers (Sénat, et AN de la législature courante) | 90 % |
| Taux de liaison amendements → dossiers | 40 % |
| Commissions et organes | 2 900 |
| Commissions et organes de l'Assemblée | 2 800 |
| Commissions et organes du Sénat | 35 |
| Réunions | 6 000 |
| Taux de liaison réunions → commissions | 85 % |

Le périmètre des taux de liaison au Sénat commence en 2024 parce que les amendements des sessions antérieures ne sont pas ingérés : les compter mesurerait le périmètre de l'ingestion, pas la qualité du rattachement.

#### Rapports informatifs (sans effet sur le code de sortie)

- **Intégrité des scrutins multi-amendements** : pour chaque scrutin portant sur des « amendements identiques », les numéros extraits du titre sont comparés aux amendements rattachés (manquants, en trop).
- **Liens des sujets** : couverture des liens « construction » et « contexte », et vérification HTTP d'un échantillon de 10 liens (délai de 5 s).

### `check-ia-quality`

Code : `services/ingestion/src/checks/ia-quality.ts`. Il relit le champ `enjeux` des **sujets** et le résumé `resume_ia` des **dossiers** et les confronte aux votes réels des groupes cités.

| Défaut détecté | Seuil maximal |
|---|---|
| Inversion pour/contre : un groupe décrit comme favorable alors qu'il a voté contre, ou l'inverse | 70 |
| Abstention décrite comme un vote pour ou contre | 90 |
| Position prêtée à un groupe qui n'a aucun vote sur l'entité | 20 |

Le signal « groupe pesant dans les votes mais jamais mentionné » est calculé et affiché, sans effet sur le résultat.

La détection des inversions repose sur des expressions régulières appliquées au voisinage de chaque nom de groupe ; elle produit des faux positifs, et ses seuils sont documentés dans le code comme des dettes à ramener vers zéro plutôt que comme des tolérances.

### Tests unitaires

Les tests de l'ingestion (`*.test.ts` à côté des fichiers testés) couvrent notamment les parsers de sources (syceron, comptes rendus de commission, avis de commission, agenda et vidéos du Sénat, candidatures), les rattachements (débats ↔ scrutins, amendement ↔ scrutin, article ↔ scrutin), la nature des scrutins, les prompts IA et la configuration des contrôles de qualité. L'API a ses propres tests Vitest dans `apps/api/src`. La CI (GitHub Actions) lance le lint, les tests et le build à chaque push et pull request sur `master` ; elle ne lance ni `check-quality` ni `check-ia-quality`, qui ont besoin d'une base remplie.
