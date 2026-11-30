# Suivi des paiements

Le module ajoute trois écrans au menu **Paiement** du back-office, et un encart sur chaque fiche commande.

## Pour une commande précise

Ouvrez la commande dans **Commandes → Commandes** et descendez jusqu'à l'encart **ComNpay**. Vous y trouvez :

- le numéro de transaction ComNpay, le type de paiement, l'état, le montant, le montant remboursé ;
- les remboursements, avec leur motif et la réponse de ComNpay ;
- l'échéancier, pour un paiement en 3 fois ;
- les actions : rembourser, encaisser ou annuler une pré-autorisation.

## Transactions ComNpay

Toutes les tentatives de paiement, y compris celles qui n'ont pas donné de commande : paiements refusés, abandonnés ou encore en attente. C'est le seul écran qui les montre.

- Filtres par numéro, client, type, état, environnement, date.
- Export CSV.
- Lien vers la commande.
- Bouton **Vérifier**, qui demande à ComNpay ce qu'il est advenu du paiement et met la transaction à jour.

## Tableau de bord ComNpay

Une vue d'ensemble, filtrable par période, environnement et devise.

| Indicateur | Ce qu'il mesure |
|---|---|
| Montant encaissé | ce qui a été réellement débité, avant remboursements |
| Remboursé, net | les remboursements faits depuis le module, et le solde |
| Paiements acceptés, panier moyen | |
| Taux d'acceptation | acceptés / (acceptés + refusés) |
| Refusés, en erreur | |
| Sans réponse | paiements en attente de notification |
| Échéances à venir | reste à percevoir des paiements en 3 fois |
| À encaisser | pré-autorisations en attente |

Le tableau de bord affiche une alerte quand un paiement est sans notification depuis plus de 30 minutes, ou quand une échéance de paiement en 3 fois a échoué.

En environnement d'homologation, un bandeau rappelle que les montants sont des paiements de test.

## Journaux ComNpay

Le détail de chaque échange : redirection du client, retour, notification ou rattrapage, remboursements, e-mails. Filtrez sur le numéro de transaction dans la colonne « Référence » pour reconstituer l'histoire d'un paiement.

Les signatures, les clés, les données de carte et les données personnelles du client y sont masquées.

## Retrouver un paiement dans le back-office ComNpay

Le numéro de transaction affiché par le module est celui que ComNpay appelle « Transaction number ». Il a la forme `<numéro de panier>-<8 caractères>`.

- **De ComNpay vers la commande** : dans Transactions ComNpay, filtrez sur ce numéro ; la colonne Commande mène à la fiche.
- **De la commande vers ComNpay** : le numéro figure dans l'encart ComNpay, et c'est aussi l'« ID de transaction » du paiement sur la fiche commande.
