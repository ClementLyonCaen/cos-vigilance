# CLAUDE.md — C.OS - VIGILANCE (Web App)

Point d'entrée pour toute session de travail sur ce dépôt. À lire en premier.

## CultOS (socle commun)
Cette app fait partie de CultOS (C.OS), l'environnement applicatif interne de Cultplace.
- Le socle commun est dans le dépôt `ClementLyonCaen/cultos`, fichier `SOCLE.md` : stack, référentiels (ETB, activités, période), liens entre apps, conventions. Cette app l'applique sans le redéfinir.
- Quand une décision touche plusieurs apps (données partagées, référentiels, fournisseurs, API, authentification, charte), la signaler à Clément, proposer la modification de `SOCLE.md` et la pousser après sa validation.
- Ne jamais inventer de données de référence (codes ETB, fournisseurs, montants…) : laisser « à définir » tant que Clément ne les a pas fournies.
- Le dossier racine est déployé tel quel sur Azure Static Web Apps. Les fichiers `.md` sont bloqués à l'accès public via `staticwebapp.config.json`.
- Avant toute analyse ou affirmation sur l'état de l'app, regarder toutes les branches et les PR ouvertes (`git ls-remote --heads origin`, liste des PR), pas seulement `main`, et identifier quelle version tourne sur le site utilisé par Clément (production ou prévisualisation de PR). Ne jamais conclure à partir d'une seule branche.

## But de l'application
Gérer l'**obligation de vigilance** de Cultplace envers ses fournisseurs : pour les fournisseurs concernés (cumul des demandes Payme > 5 000 € TTC sur 12 mois glissants, tout le groupe, voir cahier des charges §5), demander, déposer et valider tous les 6 mois les documents obligatoires.
Le besoin fonctionnel détaillé est dans [docs/cahier-des-charges.md](docs/cahier-des-charges.md) (_v1 en cours de validation_).

## Stack technique
Web App (pas de PowerApp, décision D1). Par défaut, celle du socle (`SOCLE.md` §3) : site statique sans compilation, connexion Microsoft 365 (MSAL), listes SharePoint via Microsoft Graph délégué, Azure Static Web Apps (plan gratuit), déploiement GitHub Actions.
- Fusion sur `main` → déploiement en production (URL : _à définir_).
- Pull request vers `main` → site de prévisualisation (plan gratuit : 3 maximum ; les PR qui ne modifient que des `.md` ou `docs/` n'en créent pas).

## Carte du code
_Vide pour l'instant (aucun code)._

## Règles de travail (à respecter)
1. **Le dépôt est la seule source de vérité.** Toute information importante (décision, besoin, état d'avancement) est écrite dans le dépôt, pas seulement dans une conversation.
2. **Début de session** : cloner le dépôt, lire ce fichier, [BACKLOG.md](BACKLOG.md) et la dernière entrée de [docs/journal.md](docs/journal.md) avant toute chose.
3. **Pendant la session** : travailler sur une **branche dédiée**, jamais directement sur `main` (une fusion = mise en production). Proposer une pull request que Clément relit et fusionne lui-même.
4. **Fin de session** (« clôture la session ») : mettre à jour `docs/journal.md`, `BACKLOG.md` et, si besoin, `docs/decisions.md` et `CHANGELOG.md`.
5. **Reprise des données** : à chaque évolution du format des données, prévoir la migration des données existantes. Ne jamais renommer ni supprimer une colonne de liste sans migration. Ne pas renommer les colonnes des listes partagées avec les PowerApps (ex. liste des fournisseurs).
6. Langue : français (code commenté, documentation, échanges). Clément débute : expliquer les manipulations GitHub/Azure nécessaires.
7. Les règles légales (seuil, documents, périodicité) sont des paramètres de gestion décrits par Clément, pas une validation juridique.
8. **Ne jamais écrire comme un fait ce que Clément n'a pas dit.** Dans les documents, toute déduction (lecture d'un fichier, d'une liste, d'un usage constaté) est marquée « Hypothèse » et toute idée de Claude « Proposition ». Seul ce que Clément a dit est marqué « [Décidé] ». En cas de doute, poser la question.

## Documentation
- [docs/cahier-des-charges.md](docs/cahier-des-charges.md) — besoin fonctionnel
- [docs/decisions.md](docs/decisions.md) — choix techniques et leur raison
- [docs/journal.md](docs/journal.md) — résumé de chaque session
- [BACKLOG.md](BACKLOG.md) — en cours / à faire / idées / fait
- [CHANGELOG.md](CHANGELOG.md) — versions livrées
- [README.md](README.md) — présentation courte
