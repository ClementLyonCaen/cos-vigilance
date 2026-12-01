# Décisions techniques

Chaque décision : date, décision, raison, conséquences. Numérotation propre à ce dépôt (D1, D2…). Les décisions transverses sont aussi consignées dans `SOCLE.md` (dépôt `cultos`).

## D1 — 01/12/2026 — Web App CultOS, pas de PowerApp
- Décision : l'app est une Web App CultOS (socle §3), pas une PowerApp.
- Raison : choix de Clément, cohérent avec la sortie progressive de PowerApps prévue par le socle.
- Conséquences : stack du socle (MSAL, Graph délégué, Azure SWA gratuit) ; mails et éventuelles automatisations via Power Automate.

## D2 — 01/12/2026 — Règle du seuil
- Décision : fournisseur concerné quand la somme TTC de ses demandes `REGLEMENTS DEMANDES` (hors statuts REFUSE et ANNULE), datées par leur date de dépôt, dépasse 5 000 € sur 12 mois glissants, tous BU et sociétés confondus.
- Raison : choix de Clément ; 5 000 € TTC est plus exigeant que l'obligation à 5 000 € HT, et le TTC est le montant disponible dans Payme.
- Conséquences : conformité exigée sur la période de vigilance, même a posteriori, mais pas de relance d'un fournisseur sans nouvelle activité (cahier des charges §5.1).

## D3 — 01/12/2026 — Statut écrit dans `FOURNISSEURS CULTPLACE`
- Décision : l'app met à jour la colonne existante `VIGILANCE` (NON RECU, VALIDE, OBSOLETE, NON CONCERNE, ATTENTE VALIDATION) sans en changer les valeurs.
- Raison : la liste est partagée avec les PowerApps (Payme, Fournisseurs) ; un futur blocage pourra s'appuyer dessus.
- Conséquences : décision transverse à reporter dans `SOCLE.md` après validation ; vérifier les droits d'écriture des users.
