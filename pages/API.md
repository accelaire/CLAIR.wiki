# API

Base URL : `http://localhost:3001`

### Endpoints principaux

```
GET  /health                              # Health check
GET  /health/ready                        # Readiness (DB + Redis)

# Parlementaires (endpoint unifié)
GET  /api/v1/parlementaires               # Liste (filtrable par chambre, groupe, etc.)
GET  /api/v1/parlementaires/groupes       # Groupes politiques
GET  /api/v1/parlementaires/compare       # Comparer 2-4 parlementaires
GET  /api/v1/parlementaires/:slug         # Fiche détaillée

# Députés (Assemblée Nationale)
GET  /api/v1/deputes                      # Liste des 577 députés
GET  /api/v1/deputes/groupes              # Groupes politiques AN
GET  /api/v1/deputes/:slug                # Détail d'un député

# Sénateurs (Sénat)
GET  /api/v1/senateurs                    # Liste des 348 sénateurs
GET  /api/v1/senateurs/groupes            # Groupes politiques Sénat
GET  /api/v1/senateurs/:slug              # Détail d'un sénateur

# Groupes politiques
GET  /api/v1/groupes                      # Tous les groupes (filtre chambre)
GET  /api/v1/groupes/:chambre/:slug       # Détail d'un groupe avec membres
GET  /api/v1/groupes/:chambre/:slug/stats # Statistiques du groupe

# Scrutins (votes au Parlement)
GET  /api/v1/scrutins                     # Liste (AN + Sénat, filtres avancés)

# Dossiers législatifs
GET  /api/v1/dossiers                     # Liste avec filtres (état, chambre, procédure)
GET  /api/v1/dossiers/:uid                # Détail avec scrutins et amendements liés

# Lobbying (HATVP)
GET  /api/v1/lobbying                     # Liste des représentants d'intérêts
GET  /api/v1/lobbying/stats               # Statistiques lobbying
GET  /api/v1/lobbying/secteurs            # Secteurs d'activité

# Recherche globale (Meilisearch)
GET  /api/v1/search                       # Recherche multi-entités

# Analytics
GET  /api/v1/analytics/stats              # Statistiques globales
GET  /api/v1/analytics/timeline           # Timeline des votes
GET  /api/v1/analytics/heatmap            # Heatmap des votes

# Homepage
GET  /api/v1/homepage                     # Données agrégées pour la page d'accueil
```

Documentation Swagger : http://localhost:3001/docs

L'API utilise un cache Redis avec des TTL adaptés par endpoint :
- Homepage : 27h (survit au cycle sync quotidien + marge de rebuild)
- Scrutins / Dossiers : 1h
- Lobbying / Analytics : 12h

Un cache warming s'exécute après chaque sync pour pré-charger les pages les plus consultées.
