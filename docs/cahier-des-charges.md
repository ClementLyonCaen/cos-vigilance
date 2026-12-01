# Cahier des charges — C.OS - VIGILANCE

> **Statut : v1 en cours de validation (01/12/2026).** Phase de pré-projet : on définit le besoin, rien n'est construit.
> Légende : **[Décidé]** = dit par Clément (01/12/2026) · **Proposition** = proposition de Claude, à valider · **Hypothèse** = déduction de Claude non confirmée · ❓ = question ouverte (liste au §12). Tout ce qui n'a pas été dit par Clément porte l'une de ces mentions.
> Les règles légales (seuil, pièces, périodicité) sont des paramètres de gestion fixés par Clément, pas une validation juridique.

## 1. Contexte
- Cultplace doit vérifier, pour ses fournisseurs dépassant un certain volume d'affaires, qu'ils sont en règle (identité, URSSAF, fisc, assurance) : c'est l'**obligation de vigilance**.
- Organisation actuelle : suivis Excel tenus par BU (ex. Belvedere : `Obligation_Vigilance_Suivi_V2.xlsx`, onglets PROG-RETRO, PROG-Cession, RESTAURATION, AUTRES…) et pièces rangées dans des dossiers SharePoint par fournisseur (ex. `Belvedere/Administration/Documents/VIGILANCE/ATTESTATIONS/…`, `Cultplace/Compta_Documents/2 FOURNISSEURS/VIGILANCE CULTPLACE/…`). La notice envoyée aux fournisseurs est `NOTICE OBLIGATIONS DE VIGILANCE - BIEN PUBLIC.pdf` (MAJ 30/01/2026).

## 2. Problèmes à résoudre
- Pas de vision consolidée par fournisseur : le cumul toutes BU confondues se fait à la main. **Hypothèse** (déduite des suivis Excel tenus par BU, à confirmer).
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

### 5.1 Période de vigilance et conformité exigée
**[Décidé]** La période de vigilance est toute la durée pendant laquelle le cumul des demandes du fournisseur sur les 12 derniers mois dépasse 5 000 €. Une conformité est exigée sur cette période, même a posteriori si rien n'a été reçu.

**[Décidé]** Mais on ne relance pas un fournisseur avec qui il n'y a plus de business. Exemple de Clément : une seule facture de 6 000 € le 05/05/2025, plus rien ensuite. On veut sa conformité au 05/05/2025 (à un mois près), mais on ne lui redemande pas de pièces le 05/11/2025.

**[Décidé]** Règle validée par Clément le 01/12/2026 :
1. Cumul glissant à une date J = somme des demandes (hors REFUSE / ANNULE) déposées entre J − 12 mois (exclu) et J (inclus).
2. Une demande est **soumise à vigilance** si, en l'ajoutant, le cumul 12 mois du fournisseur dépasse 5 000 € (c'est le cas de la demande qui fait franchir le seuil et de toutes les suivantes tant qu'on reste au-dessus).
3. Chaque demande soumise à vigilance doit être **couverte** : à sa date de dépôt (tolérance d'un mois, paramétrable), chaque pièce exigée doit être valide.
4. Le fournisseur est **conforme** si toutes ses demandes soumises à vigilance sont couvertes ; sinon il est **non conforme** et on sait exactement quelles dates il faut couvrir.
5. Le renouvellement (« Expire bientôt », 1 mois avant la fin de validité) n'est signalé que si le fournisseur est encore **actif**. **Proposition** : actif = au moins une demande soumise à vigilance dans les 6 derniers mois (paramétrable). Si une nouvelle demande arrive plus tard alors que les pièces ont expiré, il redevient « À demander ».

Exemple : 6 000 € le 05/05/2025 puis rien → seule la demande du 05/05/2025 doit être couverte (pièces valides entre le 05/04 et le 05/06/2025) ; aucune relance en novembre.

- **[Décidé]** Le but est de travailler sur l'avenir, pas de récupérer des attestations anciennes. **Proposition** : la conformité n'est exigée que pour les demandes déposées à partir d'une **date de démarrage** paramétrable (par défaut la mise en service de l'app). Les demandes antérieures comptent quand même dans le cumul 12 mois (pour savoir qui est déjà au-dessus du seuil au démarrage), mais n'ont pas à être couvertes.
- Seuil : **Proposition** « strictement plus de 5 000 € » (c'est ta formulation « plus de 5 000 € »).

### 5.2 Exemptions
**[Décidé]** Sont exemptés : sociétés du groupe, institutions, organismes sociaux, impôts, bailleurs, banques, fournisseurs d'énergie ; liste à compléter au fil de l'eau. Une exemption est posée fournisseur par fournisseur par un super admin, motif optionnel.
- **Proposition** : liste de motifs prédéfinis (Société du groupe, Institution / administration, Organisme social ou fiscal, Bailleur, Banque / assurance, Énergie / télécom, Autre) + commentaire libre ; date et auteur de l'exemption conservés.

## 6. Pièces exigées
**[Décidé]** La pièce dépend de la colonne `TYPE_STRUCTURE` de `FOURNISSEURS CULTPLACE`. Source : notice PDF et `Tableau recap DOCUMENTS Vigilance 220126.xlsx`.

**[Décidé]** Valeurs de `TYPE_STRUCTURE` : ENTREPRISE (colonne « Société » ci-dessous), AUTO ENTREPRISE, ASSOCIATION, SALARIE.E (**exempté**), INSTITUTION (**exempté**). Champ vide ou NON RENSEIGNE : **pas d'exemption** par défaut ; **Proposition** : le fournisseur apparaît « Type à renseigner » et l'app demande de compléter le type avant de lister les pièces.

| Pièce | Association | Société | Auto-entrepreneur |
|---|---|---|---|
| Identité | Déclaration en préfecture (récépissé ou extrait JOAFE) | Kbis de moins de 3 mois | Certificat INSEE (avis de situation SIRENE) |
| URSSAF | Attestation de vigilance ; si pas de salarié : attestation sans personnel + attestation sur l'honneur | idem | Attestation de vigilance |
| Fisc | Attestation de régularité fiscale (même non assujettie à la TVA) | Attestation de régularité fiscale | Si assujetti TVA : attestation de régularité fiscale ; sinon : attestation sur l'honneur |
| Assurance | Attestation RC de l'année en cours | idem | idem |
| Licence d'entrepreneur de spectacles | **[Décidé]** exigée pour les organisateurs / la prog | idem | idem |

- Le contrat signé n'est **pas** une pièce de vigilance **[Décidé]**.
- **[Décidé]** Licence exigée pour un fournisseur choisi comme **prestataire principal** d'un événement dans l'app C.OS - PROG (par opposition aux autres fournisseurs : matériel son, sécurité…). Lien inter-apps à reporter dans `SOCLE.md`.
- Lu dans le dépôt `prog-app-2027` (`main`, 01/12/2026, décision D15 de COS PROG) : le partenaire d'un événement est stocké dans la liste `PROG_EVENEMENTS`, colonnes `FOURNISSEUR_ID` (id de l'élément dans `FOURNISSEURS CULTPLACE`) et `PARTENAIRES` (nom) ; un seul partenaire par événement. Les prestataires des lignes de charges (son, sécu…) sont dans le bilan, à part. **Hypothèse** : « prestataire principal » = ce partenaire de l'événement. **Proposition** : licence exigée dès que le fournisseur est partenaire d'au moins un événement ; l'app lit `PROG_EVENEMENTS` par `FOURNISSEUR_ID` (les partenaires encore « à relier » sans id ne sont pas détectés).

### 6.1 Validité
**[Décidé]** Renouvellement tous les 6 mois tant que le cumul 12 mois glissants dépasse le seuil. La validité court à partir de la **date du document** : une attestation datée du 12/02 vaut jusqu'au 12/08 ; on s'en inquiète à partir du 12/07 (1 mois avant).
- **[Décidé]** On suit la notice : Kbis = 3 mois ; attestation URSSAF, attestation sans personnel, attestation de régularité fiscale, attestations sur l'honneur = 6 mois ; RC = année en cours (jusqu'au 31/12).
- **Hypothèse** (la notice ne donne pas de durée) : déclaration en préfecture et certificat INSEE sans expiration ; licence valable jusqu'à sa date de fin indiquée.
- **[Décidé]** Une pièce couvre uniquement les dates de sa période de validité : une attestation du 31/12/2025 vaut jusqu'au 30/06/2026, elle couvre donc mai et juin 2026 mais pas juillet ni août.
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
- **[Décidé]** Les users ont le droit « Collaboration » (contribute) sur `FOURNISSEURS CULTPLACE` : l'app peut y écrire `VIGILANCE` et `MAIL` directement avec le jeton de l'utilisateur.
- Pièces à accès restreint mais déposées par les users : SharePoint ne sait pas facilement donner « écriture sans lecture ». Piste : dépôt via un flow Power Automate qui range le fichier dans la bibliothèque restreinte. À étudier.
- Décisions transverses à reporter dans `SOCLE.md` après validation : colonnes `VIGILANCE_ROLE` / `VIGILANCE_ETB` de `USERS`, écriture de l'app dans `FOURNISSEURS CULTPLACE`.

## 10. Écrans (proposition)
1. **Fournisseurs** : tableau avec nom, type de structure, cumul 12 mois glissants, statut, prochaine échéance, users concernés ; filtres « Mes fournisseurs », « Concernés », par statut ; tri par montant ou échéance.
2. **Fiche fournisseur** : cumul et graphique des 12 derniers mois, périodes de vigilance, pièces exigées avec leur état (validée jusqu'au…, manquante, à valider, refusée), historique des pièces et des demandes, boutons « Préparer le mail » et « Déposer une pièce ».
3. **À valider** (admins) : file des pièces déposées, avec la pièce en aperçu, les contrôles date / SIREN et les boutons Valider / Refuser.
4. **Paramètres** (super admins) : exemptions, durées, seuil, rôles.

## 11. Données existantes
- `REGLEMENTS DEMANDES` (Payme) : `FOURNISSEUR` (lookup vers `NOM`), `STATUT`, `MONTANTTTC`, `Created` (date de dépôt) **[Décidé]**.
- `FOURNISSEURS CULTPLACE` : `NOM` (unique), `RAISON SOCIALE` (peut avoir des doublons), SIRET (unique, parfois vide), `TYPE_STRUCTURE`, `MAIL`, `VIGILANCE` (NON RECU, VALIDE, OBSOLETE, NON CONCERNE, ATTENTE VALIDATION), users ayant fait des demandes. ❓ Nom de la colonne des users.
- Reprise de l'historique Excel : pas pour l'instant, éventuellement plus tard **[Décidé]**.

## 12. Questions ouvertes
1. ❓ Date de démarrage (proposition §5.1).
2. ❓ Confirmer que le prestataire principal = le partenaire de l'événement dans COS PROG (§6).
3. ❓ Visibilité des fournisseurs pour un user (proposition §4).
4. ❓ Contenu du mail de demande.
5. ❓ Validation pièce par pièce ou dossier complet (proposition §7.3).
6. ❓ Stockage des pièces : nouvelle bibliothèque dédiée ou dossiers existants.
7. ❓ Nom de la colonne des users dans `FOURNISSEURS CULTPLACE`.
8. ❓ Plus tard : niveau du blocage éventuel (demande Payme, validation tréso, paiement) ; fournisseurs étrangers.
