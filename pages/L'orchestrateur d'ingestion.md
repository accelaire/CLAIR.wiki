L'ingestion est une CLI Node.js (`services/ingestion/src/cli.ts`, bâtie sur commander) qui télécharge les sources publiques, les transforme et les écrit dans PostgreSQL, puis relie les entités entre elles, calcule les statistiques et génère les résumés IA. Il n'y a ni file de messages ni worker permanent : chaque commande s'exécute puis rend la main, avec une concurrence bornée par `p-limit`.

### Deux passages planifiés en production

| Service Railway | Planification (UTC) | Heure de Paris | Commande |
|---|---|---|---|
| Ingestion nightly | `0 3 * * *` | 5 h en heure d'été, 4 h en heure d'hiver | `node --max-old-space-size=6144 services/ingestion/dist/cli.js smart-sync --all` |
| Ingestion intraday | `0 6-21/2 * * *` | toutes les deux heures de 8 h à 22 h en été (7 h à 21 h en hiver) | `node services/ingestion/dist/cli.js sync-intraday` |

Railway exprime ses crons en UTC ; l'heure locale glisse donc d'une heure au changement d'heure. Les deux services sont construits depuis `services/ingestion/Dockerfile`, seul à installer `pdftotext`.

Le passage **intraday** ne rafraîchit que ce qui change dans la journée : l'agenda du Sénat (de J-2 à J+2), les vidéos du Sénat (séances et commissions) et celles de l'Assemblée. Il ne touche ni aux scrutins, ni aux amendements, ni aux dossiers, ni aux statistiques.

### Le batch nocturne : `smart-sync --all`

```mermaid
flowchart TD
    A[Cron Railway] --> B[Événements institutionnels<br/>liste curée dans le code]
    B --> C{Pour chacune des 22 sources,<br/>dans l'ordre}
    C -->|ETag / Last-Modified inchangés| D[Ignorée<br/>sync_logs : skipped]
    C -->|changée, ou source « toujours »| E[Synchronisée<br/>sync_logs : started puis completed / failed]
    D --> C
    E --> C
    C -->|fin de la boucle| F[Rattachements entre entités]
    F --> G[Statistiques]
    G --> H[Sujets, liens, compteurs, VACUUM ANALYZE]
    H --> I[Déclarations HATVP]
    I --> J[Enrichissement IA]
    J --> K[Pause de 120 s, puis reconstruction<br/>du cache de la page d'accueil]
```

#### 1. Événements institutionnels

La liste des repères de l'agenda (élections, bornes de session, suspensions, échéances budgétaires) est écrite en dur dans `workers/evenements.ts` et poussée par un upsert idempotent sur son `slug`. Aucun appel réseau.

#### 2. Les sources, dans cet ordre

L'ordre suit les dépendances : les commissions avant les députés (dont les mandats pointent vers les commissions), les parlementaires avant les votes, etc.

1. `assemblee_nationale:commissions`
2. `assemblee_nationale:deputes`
3. `senat:senateurs`
4. `senat:senateurs_histo`
5. `senat:bureaux`
6. `assemblee_nationale:scrutins`
7. `senat:scrutins`
8. `assemblee_nationale:amendements`
9. `senat:amendements`
10. `assemblee_nationale:dossiers`
11. `senat:dossiers`
12. `assemblee_nationale:interventions`
13. `senat:interventions`
14. `hatvp:lobbyistes`
15. `assemblee_nationale:reunions`
16. `assemblee_nationale:seances_odj`
17. `senat:agenda`
18. `senat:reunions`
19. `senat:dossier_commissions`
20. `senat:videos`
21. `assemblee_nationale:videos`
22. `interieur:candidatures`

Le détail de chaque source est dans [Source des données](Source-des-données). Les résultats des élections et les mandats locaux des candidats ne sont dans aucun des deux batchs : ils se lancent à la main (voir [Commandes CLI](Commandes-CLI)).

**Fraîcheur.** Avant de télécharger, le batch compare l'`ETag` et le `Last-Modified` de la ressource à ceux enregistrés dans `source_states`. S'ils sont identiques, la source est ignorée (sauf avec `--force`). Les sources sans en-tête exploitable sont marquées « toujours » et relues à chaque passage.

**Échecs.** Une source en échec est journalisée (`sync_logs.statut = 'failed'`) et n'arrête pas le batch. Le processus ne sort en erreur que si **toutes** les sources à traiter ont échoué : Railway relance le service en cas d'échec (`ON_FAILURE`), et rejouer un batch entier pour une seule source en échec reviendrait à resolliciter toutes les autres.

#### 3. Rattachements

Chaque étape ne tourne que si une source concernée a changé, et son échec n'est pas bloquant.

| Condition | Étape |
|---|---|
| interventions ou scrutins | Rattacher les débats de l'Assemblée aux scrutins qu'ils précèdent (table `intervention_scrutin`), puis ceux du Sénat |
| interventions ou amendements | Rattacher les prises de parole à leur dossier, via le numéro de texte en discussion |
| réunions | Ingérer les débats de commission de l'Assemblée et les avis de commission sur les amendements, pour les réunions des 60 derniers jours |
| amendements ou scrutins | Scraper les pages des scrutins encore sans amendement (Assemblée : 30 derniers jours ; Sénat : nouveaux scrutins) |
| dossiers ou scrutins | Scrutins → dossiers : suppression des liens vers un dossier d'une autre législature, puis rattachement Sénat, TF-IDF sur les titres, titre (Assemblée), numéro de texte, titre de loi promulguée |
| amendements, scrutins ou dossiers | Scrutins ↔ amendements (table de jointure), puis propagation du dossier vers les amendements (via leurs scrutins, via `texte_ref`, entre amendements d'un même texte) |
| scrutins | Classement de la nature des scrutins encore non classés (`nature_vote`) |

L'ordre compte : le rattachement scrutin → dossier précède le rattachement scrutin → amendement, qui s'appuie sur le dossier pour éviter les faux positifs.

#### 4. Étapes exécutées dès qu'au moins une source a changé

Avec `--all`, les événements institutionnels et les sources « toujours » comptent comme changés : **ces étapes tournent donc chaque nuit.**

1. **Statistiques** (sauf `--skip-stats`) : réalignement de `parlementaires.actif` sur « a un mandat en cours », statistiques des parlementaires, des groupes, alliances entre groupes, positions par thématique.
2. **Sujets** : génération incrémentale (regroupement des dossiers AN et Sénat), liens « construction » (documents officiels), liens « contexte » (vie-publique.fr et Wikipédia, en incrémental).
3. **Compteurs dénormalisés** des sujets (`dossier_count`, `scrutin_count`, `date_dernier_vote`).
4. **`VACUUM ANALYZE`** sur `scrutins`, `amendements`, `dossiers_legislatifs`, `parlementaires`, `votes`, `interventions`.
5. **Déclarations HATVP** des parlementaires.
6. **Statut des sujets**, recalculé à partir de l'état de leurs dossiers.
7. **Enrichissement IA**, en cascade : scrutins, dossiers, sujets, descriptions d'amendements par groupe, fiches parlementaires jamais générées, puis 25 fiches tirées au hasard parmi celles non rafraîchies depuis 25 jours. Voir [Enrichissement IA](Enrichissement-IA).

#### 5. Cache de la page d'accueil

La CLI attend 120 s, puis appelle `POST /api/v1/homepage/warm` (invalidation) et `GET /api/v1/homepage` (reconstruction), authentifiée par `CLAIR_INTERNAL_SECRET`, chaque appel étant borné à 120 s. Sans ce secret, l'étape est sautée. Les autres entrées du cache Redis de l'API ne sont pas invalidées : elles expirent selon leur durée de vie (voir [API](API)).

### Traçabilité

- `source_states` : une ligne par source, avec le dernier `ETag`, le dernier `Last-Modified`, la date de dernière synchronisation réussie et celle de dernière vérification.
- `sync_logs` : une ligne par source et par passage, avec le statut (`started`, `completed`, `failed`, `skipped`), les compteurs et l'erreur éventuelle.
- `pnpm ingestion:status` affiche la fraîcheur de toutes les sources.

### Modules principaux (`services/ingestion/src/workers/`)

| Fichier | Rôle |
|---|---|
| `sync.ts` | Synchronisation de chaque source, rattachements, orchestration `smartSync` et `syncIntraday` |
| `stats-calculator.ts` | Présence, loyauté, participation, alliances, thématiques |
| `mandats.ts`, `backfill-mandats.ts`, `senat-histo.ts` | Mandats parlementaires multi-législatures, anciens sénateurs, mandature du Sénat au renouvellement |
| `changement-chambre.ts` | Un député élu sénateur garde sa fiche, qui passe au Sénat ; son identifiant de l'Assemblée est conservé dans `parlementaires_identifiants` |
| `interventions-syceron.ts`, `interventions-commission.ts`, `avis-commission.ts` | Débats de séance et de commission de l'Assemblée, avis de commission |
| `link-debats-scrutins.ts`, `link-debats-scrutins-senat.ts`, `link-interventions-dossiers.ts`, `segmenter-debats-senat.ts` | Rattachement des débats aux scrutins et aux dossiers |
| `sujet-generator.ts`, `sujet-links-generator.ts` | Sujets et leurs liens sortants |
| `ia-enrichment.ts`, `parlementaire-enrichment.ts` | Enrichissement IA |
| `declarations-sync.ts` | Déclarations HATVP |
| `senat-bureaux.ts`, `senat-dossier-commissions.ts` | Scraping des bureaux et des saisines des commissions du Sénat |
| `textes-articles.ts` | Texte des articles des textes de l'Assemblée |
| `evenements.ts` | Liste curée des événements institutionnels |

La commande `schedule` (fichier `src/scheduler.ts`) lance un planificateur `node-cron` dans le processus. Elle n'est **pas** utilisée en production, où la planification est confiée à Railway.
