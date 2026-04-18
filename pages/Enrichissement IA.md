# Enrichissement IA

CLAIR utilise **Mistral Small** (`mistral-small-latest`) pour générer du contenu accessible à partir des données parlementaires brutes. L'objectif est de rendre compréhensibles des documents techniques — scrutins, dossiers législatifs, fiches de parlementaires — pour un public non-expert, sans jamais inventer de faits ni exprimer d'opinion.

Tout contenu généré est clairement labellisé "Généré par IA" dans l'interface.

---

## Entités enrichies

### Scrutins

**Champ généré** : `resumeIA`

Une synthèse de 1 à 3 phrases expliquant ce qui a été voté et son impact concret pour les citoyens. Le modèle reçoit le titre du scrutin, son résultat, son type et les exposés sommaires des amendements concernés.

**Affiché** : section "En clair" en haut de la page détail d'un scrutin, avant les onglets votes/amendements.

---

### Dossiers législatifs

**Champs générés** : `resumeIA`

Le résumé (3–5 phrases) couvre deux volets :
1. **Description** — de quoi s'agit-il, qu'est-ce qui a été décidé, quel impact ?
2. **Positions politiques** — synthèse des votes des groupes sur le texte principal et les articles clés, avec nuances si un groupe a des positions différentes sur le texte et ses articles.

Le modèle reçoit les données de votes agrégées par groupe et par type (texte entier, article, amendement).

**Affiché** : section résumé en haut de la page détail d'un dossier.

---

### Sujets parlementaires

Les sujets sont des regroupements thématiques transversaux qui croisent les dossiers AN et Sénat. C'est l'entité la plus enrichie.

**Champs générés** :
- `label` — titre court (sans sigles), compréhensible par tous
- `resume` — vue d'ensemble du sujet (3–5 phrases), synthèse cross-chambre
- `enjeux` — pourquoi ce sujet compte, positions des groupes, nuances sur les votes article par article (3–6 phrases)
- `groupeAmendementDescriptions` — JSON : pour chaque groupe politique, 1–2 phrases décrivant leur stratégie d'amendement

**Affiché** : section "Résumé" + "Enjeux" en haut de la page détail d'un sujet, avant la timeline législative et les scrutins.

---

### Fiches parlementaires

C'est l'enrichissement le plus complet. Le modèle reçoit les statistiques calculées (présence, loyauté au groupe), les mandats, les déclarations HATVP, une biographie Wikipedia et optionnellement des articles de presse récents (Tavily).

**Champs générés** :
- `resumeIA` — qui est cette personne, quel est son rôle, ce qui la distingue
- `parcoursIA` — parcours politique et professionnel, mandats passés, responsabilités
- `positionsClesIA` — prises de position politiques, votes notables, combats portés
- `faitsNotablesIA` — faits vérifiables : réalisations, controverses, citations marquantes

**Affiché** : quatre cartes sur la fiche d'un député ou sénateur, juste après les stats de présence/loyauté.

---

## Paramètres du modèle

| Paramètre | Valeur |
|-----------|--------|
| Modèle | `mistral-small-latest` |
| Température | 0.3 (factuel, peu de variabilité) |
| Tokens max | 512 (scrutins) à 1500 (parlementaires) |
| Retries | 3 tentatives avec backoff exponentiel |
| Concurrence | 2–3 appels parallèles |

---

## Principes des prompts

Tous les prompts partagent les mêmes contraintes :
- **Factuel et neutre** — jamais d'opinion, jamais de position inventée
- **Accessible** — expliquer les termes techniques, éviter les acronymes
- **Français** — sortie en texte brut, sans markdown ni listes
- **Strict** — ne citer que les groupes ayant effectivement voté, distinguer les alliances inhabituelles

---

## Commandes CLI

```bash
# Enrichissement complet (cascade : scrutins → dossiers → sujets → parlementaires)
pnpm run cli enrich-ia

# Par entité
pnpm run cli enrich-ia --scrutins
pnpm run cli enrich-ia --dossiers
pnpm run cli enrich-ia --sujets
pnpm run cli enrich-ia --groupe-amendements
pnpm run cli enrich-ia --parlementaires

# Options utiles
--limit <n>        # Limiter le nombre d'entités traitées
--dry-run          # Calculer sans écrire en base
--force            # Forcer la régénération (ignore le hash de contenu)
-c <n>             # Concurrence (défaut : 2-3)

# Vérification qualité
pnpm run cli check-ia-quality
# ou
pnpm --filter @clair/ingestion check-ia-quality
```

---

## Optimisation : hash de contenu

Chaque enrichissement calcule un hash à partir des données d'entrée (titre, votes, groupes…). Si les données sources n'ont pas changé depuis le dernier enrichissement, l'appel Mistral est ignoré. Cela évite de re-générer du contenu identique à chaque sync et réduit les coûts API.

Le flag `--force` court-circuite ce mécanisme.

---

## Contrôle qualité

Un check automatique détecte les **inversions de position** dans les résumés générés : cas où le modèle attribuerait à un groupe une position (`favorable`, `opposé`) contraire à son vote réel.

```bash
pnpm --filter @clair/ingestion check-ia-quality
```

Le seuil d'alerte est de **≤ 200 occurrences** suspectes (regex sur 120 caractères de contexte). Le taux de vrais positifs est faible (~5%) mais les inversions avérées sont corrigées manuellement ou en forçant une régénération ciblée.

> **Règle** : après toute modification des prompts ou du code d'enrichissement, toujours relancer ce check avant de merger.
