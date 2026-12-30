# Journal des compilations — SIT (index.html)

Format de version : MAJEURE.MINEURE.COMPILATION

| Version | Date | Résumé des modifications |
|---|---|---|
| 0.11.1 | 2026-12-30 | Gestion des rôles : le passage d'un compte en "attente" envoie désormais abonnement = 'gratuit' (la valeur 'non' était refusée par la base). |
| 0.11.2 | 2026-12-30 | Sécurité : suppression du bouton et de la fonction « Publier rubriques + événements » (elle effaçait tous les événements et familles de la base). |
| 0.12.0 | 2026-12-30 | Événements personnels : famille « Mes Événements » (abonnés), création enregistrée en base, sous-rubriques sur plusieurs niveaux (bouton ⊕), nouveau type « En cours » (période sans date de fin). |
| 0.12.1 | 2026-12-30 | « Mes Événements » : le superuser ne voit plus que ses propres éléments (comme un abonné). |
| 0.12.2 | 2026-12-30 | Bouton « Quitter » : repli sur une page vide quand le navigateur refuse de fermer l'onglet. |

# Journal des compilations — Admin utilisateurs (admin.html)

| Version | Date | Résumé des modifications |
|---|---|---|
| 0.1.0 | 2026-12-30 | Création : connexion superuser, liste de tous les comptes (e-mail, pseudo, statut, abonnement, dates), filtres, recherche, changement de statut/abonnement, bouton Valider, envoi d'un e-mail de nouveau mot de passe. |

# Journal des compilations — Éditeur ref/dep (ref_dep_editor.html)

| Version | Date | Résumé des modifications |
|---|---|---|
| 1.0.0 | 2026-12-30 | Première version numérotée. Connexion superuser (écran au démarrage, bouton en haut à droite, session conservée dans l'onglet, jeton renouvelé automatiquement). Toute écriture exige la connexion et utilise votre jeton. Une écriture qui ne modifie aucune ligne (droits refusés) est maintenant signalée au lieu de passer pour réussie. Mode « Lecture seule » possible. |
| 1.0.1 | 2026-12-30 | Correction : le titre d'une famille est désormais enregistré (seule la référence était envoyée). Refus d'un titre de famille vide. |
