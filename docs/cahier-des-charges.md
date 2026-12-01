# Cahier des charges — C.OS - VIGILANCE

> **Statut : v1 en cours de validation (01/12/2026).** Phase de pré-projet : on définit le besoin, rien n'est construit.
> Légende : **[Décidé]** = réponse de Clément du 01/12/2026 · **Proposition** = proposition de Claude, à valider · ❓ = question ouverte (liste au §12).
> Les règles légales (seuil, pièces, périodicité) sont des paramètres de gestion fixés par Clément, pas une validation juridique.

## 1. Contexte
- Cultplace doit vérifier, pour ses fournisseurs dépassant un certain volume d'affaires, qu'ils sont en règle (identité, URSSAF, fisc, assurance) : c'est l'**obligation de vigilance**.
- Organisation actuelle : suivis Excel tenus par BU (ex. Belvedere : `Obligation_Vigilance_Suivi_V2.xlsx`, onglets PROG-RETRO, PROG-Cession, RESTAURATION, AUTRES…) et pièces rangées dans des dossiers SharePoint par fournisseur (ex. `Belvedere/Administration/Documents/VIGILANCE/ATTESTATIONS/…`, `Cultplace/Compta_Documents/2 FOURNISSEURS/VIGILANCE CULTPLACE/…`). La notice envoyée aux fournisseurs est `NOTICE OBLIGATIONS DE VIGILANCE - BIEN PUBLIC.pdf` (MAJ 30/01/2026).

## 2. Problèmes à résoudre
- Pas de vision groupe de qui est concerné : le seuil se calcule à la main, BU par BU.
- Suivi dispersé (plusieurs Excel, plusieurs arborescences), difficile à prouver a posteriori.
- Pas de lien entre les pièces reçues et la liste `FOURNISSEURS CULTPLACE` utilisée par Payme.

## 3. Objectif
Une app interne qui est **l'outil de gestion de l'obligation de vigilance** : elle liste les fournisseurs, calcule automatiquement ceux qui sont concernés, affiche leur statut, aide les users à demander les pièces, permet de déposer les pièces reçues et de les faire valider par un admin, met à jour le statut dans `FOURNISSEURS CULTPLACE` et garde la preuve historique.

Hors périmètre V1 : blocage d'une demande de règlement ou d'un paiement (envisagé plus tard, ❓ à quel niveau), relances automatiques, envoi automatique des mails, dépôt direct par le fournisseur (pas d'utilisateurs externes, socle §3.1), fournisseurs étrangers, reprise de l'historique Excel.

## 4. Utilisateurs et droits
**[Décidé]** Trois rôles, admins centraux (pas par BU), stockés dans la liste `USERS` selon la convention du socle : colonnes `VIGILANCE_ROLE` et `VIGILANCE_ETB`.

| Rôle | Qui | Peut |
|---|---|---|
| User | Demandeurs Payme | Voir les fournisseurs, préparer une demande de pièces depuis sa boîte mail, déposer les pièces reçues |
| Admin | Tréso, compta | + valider / refuser les pièces |
| Super admin | CDG, DAF | + exemptions, paramètres (seuil, pièces, durées), gestion des rôles |

- **[Décidé]** Exemptions décidées par DAF / CDG (peut-être tréso), avec un motif optionnel.
- **[Décidé]** Si plusieurs users ont fait des demandes pour un même fournisseur, **tous** sont responsables de la demande de pièces.
- **[Décidé]** Les pièces sont à accès restreint (données d'identité).
- ❓ Visibilité des fournisseurs pour un user. **Proposition** : la liste complète est visible (statut, montant), avec le filtre « Mes fournisseurs » (ceux où il figure dans `FOURNISSEURS CULTPLACE`) activé par défaut ; les pièces elles-mêmes ne sont visibles que des admins, super admins et de la personne qui les a déposées.

## 5. Périmètre fournisseurs et calcul du seuil
**[Décidé]**
- V1 : uniquement les fournisseurs payés par virement, c'est-à-dire présents dans `REGLEMENTS DEMANDES` (une demande Payme = une ligne).
- Montant pris en compte : somme des demandes de `REGLEMENTS DEMANDES` dont le statut n'est **ni « REFUSE » ni « ANNULE »**.
- Montant **TTC**, seuil **5 000 € TTC** (plus exigeant que 5 000 € HT).
- Fenêtre : **12 mois glissants**, date de référence = **date de dépôt** de la demande dans `REGLEMENTS DEMANDES`.
- Seuil apprécié **pour tout le groupe** (toutes BU et sociétés confondues).
- Un fournisseur est concerné **dès qu'il dépasse le seuil** (pas d'anticipation).
- Identification du fournisseur : la colonne `FOURNISSEUR` de `REGLEMENTS DEMANDES` est un lookup vers la colonne `NOM` (unique) de `FOURNISSEURS CULTPLACE`. Le SIRET est aussi unique mais peut être absent (des fournisseurs n'ont pas de SIREN). **Proposition** : l'app relie les deux listes par l'identifiant de l'élément du lookup (plus robuste que le texte du nom).

### 5.1 Période de vigilance
**[Décidé]** On raisonne par périodes. Exemple : le cumul 12 mois glissants passe au-dessus de 5 000 € le 12/05 et redescend en dessous le 19/08 → une conformité est exigée **entre ces deux dates**, pas au-delà. Si rien n'a été reçu pour une période passée, la conformité reste exigée, **même a posteriori**.

**Proposition de calcul** (pour chaque fournisseur) :
1. Prendre ses demandes non refusées / non annulées, triées par date de dépôt.
2. Le cumul glissant à une date J = somme des demandes déposées entre J − 12 mois (exclu) et J (inclus). Il ne change qu'à deux types de dates : le dépôt d'une demande (il monte) et l'anniversaire à 12 mois d'une demande (elle sort de la fenêtre, il baisse).
3. Une **période de vigilance** commence à la date où le cumul devient > 5 000 € et se termine à la date où il repasse sous le seuil (ou est « en cours » s'il y est encore).
4. Un fournisseur est **conforme** si, pour chaque pièce exigée, les périodes de validité des pièces validées couvrent toute la période de vigilance jusqu'à aujourd'hui.
- ❓ Date de départ du calcul (historique pris en compte), ex. 01/01/2025 ?
- ❓ Le seuil est-il « > 5 000 € » ou « ≥ 5 000 € » ?

### 5.2 Exemptions
**[Décidé]** Sont exemptés : sociétés du groupe, institutions, organismes sociaux, impôts, bailleurs, banques, fournisseurs d'énergie ; liste à compléter au fil de l'eau. Une exemption est posée fournisseur par fournisseur par un super admin, motif optionnel.
- **Proposition** : liste de motifs prédéfinis (Société du groupe, Institution / administration, Organisme social ou fiscal, Bailleur, Banque / assurance, Énergie / télécom, Autre) + commentaire libre ; date et auteur de l'exemption conservés.

## 6. Pièces exigées
**[Décidé]** La pièce dépend de la colonne `TYPE_STRUCTURE` de `FOURNISSEURS CULTPLACE`. Source : notice PDF et `Tableau recap DOCUMENTS Vigilance 220126.xlsx`.

| Pièce | Association | Société | Auto-entrepreneur |
|---|---|---|---|
| Identité | Déclaration en préfecture (récépissé ou extrait JOAFE) | Kbis de moins de 3 mois | Certificat INSEE (avis de situation SIRENE) |
| URSSAF | Attestation de vigilance ; si pas de salarié : attestation sans personnel + attestation sur l'honneur | idem | Attestation de vigilance |
| Fisc | Attestation de régularité fiscale (même non assujettie à la TVA) | Attestation de régularité fiscale | Si assujetti TVA : attestation de régularité fiscale ; sinon : attestation sur l'honneur |
| Assurance | Attestation RC de l'année en cours | idem | idem |
| Licence d'entrepreneur de spectacles | **[Décidé]** exigée pour les organisateurs / la prog | idem | idem |

- Le contrat signé n'est **pas** une pièce de vigilance **[Décidé]**.
- ❓ Comment repérer un fournisseur « orga / prog » pour exiger la licence (une valeur de colonne dans `FOURNISSEURS CULTPLACE`, la nature des demandes Payme, un choix manuel dans l'app) ?
- ❓ Valeurs exactes de `TYPE_STRUCTURE` et ce qu'on fait quand elle est vide.

### 6.1 Validité
**[Décidé]** Renouvellement tous les 6 mois tant que le cumul 12 mois glissants dépasse le seuil. La validité court à partir de la **date du document** : une attestation datée du 12/02 vaut jusqu'au 12/08 ; on s'en inquiète à partir du 12/07 (1 mois avant).
- ❓ Exceptions à confirmer. **Proposition** : URSSAF, fisc, attestations sur l'honneur = 6 mois ; Kbis = 3 mois (ce que dit la notice) ou 6 mois (règle générale) ; RC = jusqu'au 31/12 de l'année ou date de fin indiquée ; préfecture / INSEE = sans expiration (identité, une fois pour toutes) ; licence = date de fin de validité indiquée.
- ❓ A posteriori : pour couvrir une période passée, accepte-t-on une pièce datée **après** cette période (ex. attestation URSSAF du 01/12 pour une période mai–août) ?
- Toutes les durées sont des paramètres modifiables par un super admin.

### 6.2 Contrôles à la validation
**[Décidé]** Au minimum : date du document et SIREN. **Proposition** : l'app affiche à côté de la pièce le SIRET connu du fournisseur et la date limite calculée ; l'admin coche « date OK » / « SIREN OK » puis valide ou refuse avec un motif.

## 7. Cycle de vie
### 7.1 Statuts (dans l'app) **[Décidé]**
Non concerné · Exempté · À demander · Demandé · Pièces à valider · Conforme · Expire bientôt · Non conforme.

### 7.2 Correspondance avec `FOURNISSEURS CULTPLACE` **[Décidé : colonne `VIGILANCE` existante]**
**Proposition** de correspondance (on garde les valeurs actuelles de la colonne, sans les renommer) :

| Statut app | Colonne `VIGILANCE` |
|---|---|
| Non concerné, Exempté | NON CONCERNE |
| À demander, Demandé | NON RECU |
| Pièces à valider | ATTENTE VALIDATION |
| Conforme, Expire bientôt | VALIDE |
| Non conforme (pièce expirée sur une période de vigilance) | OBSOLETE |

### 7.3 Circuit **[Décidé]**
1. L'app identifie les fournisseurs concernés et non conformes.
2. Le user prépare la demande **depuis sa propre boîte mail**, envoi manuel, sans copie. Adresse : colonne `MAIL` de `FOURNISSEURS CULTPLACE` (souvent vide aujourd'hui).
3. Le fournisseur répond au user par mail ; le user **dépose les pièces dans l'app**.
4. Un admin valide ou refuse.
5. L'app met à jour la colonne `VIGILANCE` de `FOURNISSEURS CULTPLACE`.

- **Proposition** pour l'étape 2 : bouton « Préparer le mail » qui ouvre un mail pré-rempli dans Outlook (destinataire, objet, liste des seules pièces manquantes pour ce type de structure, lien vers la notice) ; si `MAIL` est vide, l'app propose de le saisir et l'enregistre dans `FOURNISSEURS CULTPLACE`. La demande est tracée (date, user, pièces demandées) pour passer le statut à « Demandé ». ❓ Contenu du mail (notice en PJ, modèles d'attestation sur l'honneur).
- ❓ Validation pièce par pièce ou dossier complet. **Proposition** : pièce par pièce (un refus ne bloque pas les autres pièces, le motif est visible du user).
- Pas de relances automatiques en V1 **[Décidé]**.

## 8. Restitution et exports
Pas prioritaire **[Décidé]**, mais à prévoir à terme : tableau de bord (taux de conformité, montants demandés pour des fournisseurs non conformes) et export Excel pour un contrôle.

## 9. Architecture et contraintes techniques
**[Décidé]** Web App CultOS, pas de PowerApp. Par défaut, le socle (`SOCLE.md` §3) : site statique, connexion Microsoft 365 (MSAL), listes SharePoint via Microsoft Graph délégué, Azure Static Web Apps gratuit. Accès plus tard via une tuile de l'accueil CultOS.

**Proposition de données** (nouvelles listes, sans toucher aux colonnes existantes des listes Payme) :
- `VIGILANCE PIECES` : une ligne par pièce déposée — fournisseur (lookup), type de pièce, date du document, date de fin de validité (calculée, modifiable), fichier, déposée par / le, statut (À valider, Validée, Refusée), motif de refus, validée par / le. Aucune ligne n'est supprimée (preuve historique, **[Décidé]**).
- `VIGILANCE DEMANDES` : journal des demandes envoyées — fournisseur, user, date, pièces demandées, destinataire.
- `VIGILANCE SUIVI` : une ligne par fournisseur — exemption (oui/non, motif, par, le), licence exigée (oui/non), statut calculé, dernière mise à jour.
- `VIGILANCE PARAMETRES` : seuil, fenêtre, durées de validité, délai d'alerte, statuts de règlement exclus.
- Bibliothèque `VIGILANCE` : un dossier par fournisseur, accès restreint. ❓ Nouvelle bibliothèque ou dossiers existants (§12).

**Points de vigilance techniques**
- `REGLEMENTS DEMANDES` (≈ 10 000 lignes/an) dépasse le seuil de 5 000 éléments par vue : il faut des colonnes indexées (date de dépôt, statut, fournisseur) et des requêtes Graph filtrées (socle §3.3).
- Écrire `VIGILANCE` (et `MAIL`) dans `FOURNISSEURS CULTPLACE` demande que l'utilisateur ait le droit d'y écrire ; sinon passer par un flow Power Automate. À vérifier.
- Pièces à accès restreint mais déposées par les users : SharePoint ne sait pas facilement donner « écriture sans lecture ». Piste : dépôt via un flow Power Automate qui range le fichier dans la bibliothèque restreinte. À étudier.
- Décisions transverses à reporter dans `SOCLE.md` après validation : colonnes `VIGILANCE_ROLE` / `VIGILANCE_ETB` de `USERS`, écriture de l'app dans `FOURNISSEURS CULTPLACE`.

## 10. Écrans (proposition)
1. **Fournisseurs** : tableau avec nom, type de structure, cumul 12 mois glissants, statut, prochaine échéance, users concernés ; filtres « Mes fournisseurs », « Concernés », par statut ; tri par montant ou échéance.
2. **Fiche fournisseur** : cumul et graphique des 12 derniers mois, périodes de vigilance, pièces exigées avec leur état (validée jusqu'au…, manquante, à valider, refusée), historique des pièces et des demandes, boutons « Préparer le mail » et « Déposer une pièce ».
3. **À valider** (admins) : file des pièces déposées, avec la pièce en aperçu, les contrôles date / SIREN et les boutons Valider / Refuser.
4. **Paramètres** (super admins) : exemptions, durées, seuil, rôles.

## 11. Données existantes
- `REGLEMENTS DEMANDES` (Payme) : colonnes utiles `FOURNISSEUR` (lookup vers `NOM`), statut, montant TTC, date de dépôt. ❓ Noms internes exacts des colonnes.
- `FOURNISSEURS CULTPLACE` : `NOM` (unique), `RAISON SOCIALE` (peut avoir des doublons), SIRET (unique, parfois vide), `TYPE_STRUCTURE`, `MAIL`, `VIGILANCE` (NON RECU, VALIDE, OBSOLETE, NON CONCERNE, ATTENTE VALIDATION), users ayant fait des demandes. ❓ Noms internes exacts.
- Reprise de l'historique Excel : pas pour l'instant, éventuellement plus tard **[Décidé]**.

## 12. Questions ouvertes
1. ❓ Date de départ du calcul des périodes de vigilance (ex. 01/01/2025) ; seuil strict (> 5 000 €) ou non.
2. ❓ Comment repérer un fournisseur orga / prog qui doit fournir la licence.
3. ❓ Validité par pièce (Kbis 3 ou 6 mois, préfecture / INSEE sans expiration, RC à l'année, licence à sa date de fin).
4. ❓ A posteriori : une pièce datée après la période peut-elle la couvrir ?
5. ❓ Valeurs de `TYPE_STRUCTURE` et cas où elle est vide.
6. ❓ Visibilité des fournisseurs pour un user (proposition §4).
7. ❓ Contenu du mail de demande.
8. ❓ Validation pièce par pièce ou dossier complet (proposition §7.3).
9. ❓ Stockage des pièces : nouvelle bibliothèque dédiée ou dossiers existants.
10. ❓ Noms internes des colonnes de `REGLEMENTS DEMANDES` et `FOURNISSEURS CULTPLACE`, et droits d'écriture des users sur `FOURNISSEURS CULTPLACE`.
11. ❓ Plus tard : niveau du blocage éventuel (demande Payme, validation tréso, paiement) ; fournisseurs étrangers.
