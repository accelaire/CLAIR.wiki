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
| Scrutins sans aucun vote (hors Congrès) |
| Doublons de scrutins (numéro + chambre + session) |
| Doublons d'amendements (uid) |
| Amendements en double sous une même clé canonique |
| Prises de parole du Sénat empilées sur un même rang de séance |
| Tables sans `updated_at` tenu par la base (colonne ou trigger manquant, voir [Suivi des modifications](Suivi-des-modifications)) |
| Liaisons qui ne datent pas leur parent (cosignataires, amendement ↔ scrutin, secteurs, participants) |
| Parlementaires actifs sans groupe |
| Liens scrutin → dossier entre chambres différentes |
| Liens scrutin → dossier entre législatures différentes (AN) |
| Scrutins rattachés à une procédure sans vote : rapport ou mission d'information, ou 49.3 hors motion de censure |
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

**Le Congrès n'a pas de votes nominatifs, c'est normal.** Les scrutins du Congrès (députés et sénateurs réunis à Versailles) sont publiés par l'AN sous un uid `VTCG…` (CG pour Congrès, AN pour Assemblée) avec leurs totaux, mais sans aucune liste de votants. Ce n'est ni une perte à l'ingestion ni un scrutin cassé : il n'y a rien à réparer. Ces scrutins sont donc exclus de l'invariant « scrutins sans aucun vote » (filtre sur `source_url` contenant `/scrutins/VTCG`), ce qui ne peut masquer aucun scrutin de l'Assemblée ni du Sénat.

Au 7 octobre 2026, la base en compte un seul : `VTCGR5L16V1`, la révision constitutionnelle sur l'IVG du 4 mars 2024 (780 pour, 72 contre), ramenée par le backfill de la 16e législature. Avant l'exclusion, il faisait échouer le contrôle depuis le 23 septembre et on le redécouvrait à chaque fois.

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

Les votes sont comptés sous le groupe du **mandat** à la date du scrutin, comme dans les prompts : à l'Assemblée, le mandat de la législature du scrutin ; au Sénat, le mandat en cours à sa date. Le générateur et le contrôle partagent le même fragment SQL (`services/ingestion/src/utils/groupe-epoque.ts`). Un contrôle qui compterait sous le groupe actuel de la personne signalerait comme « groupe absent » chaque groupe d'une législature passée que le résumé cite à raison : c'était le cas jusqu'au 7 octobre 2026 (187 signalements, 0 après correction).

Les sigles successifs d'une même famille politique (FI, LFI-NUPES et LFI-NFP ; LR, UMP et DR…) sont rapprochés par leurs alias communs. LREM, le groupe du Sénat devenu RDPI, est rattaché à LAREM, car le modèle écrit « LREM » pour le groupe de l'Assemblée.

La détection des inversions repose sur des expressions régulières appliquées au voisinage de chaque nom de groupe ; elle produit des faux positifs, et ses seuils sont documentés dans le code comme des dettes à ramener vers zéro plutôt que comme des tolérances.

### Tests unitaires

Les tests de l'ingestion (`*.test.ts` à côté des fichiers testés) couvrent notamment les parsers de sources (syceron, comptes rendus de commission, avis de commission, agenda et vidéos du Sénat, candidatures), les rattachements (débats ↔ scrutins, amendement ↔ scrutin, article ↔ scrutin), la nature des scrutins, les prompts IA et la configuration des contrôles de qualité. L'API a ses propres tests Vitest dans `apps/api/src`. La CI (GitHub Actions) lance le lint, les tests et le build à chaque push et pull request sur `master` ; elle ne lance ni `check-quality` ni `check-ia-quality`, qui ont besoin d'une base remplie.
