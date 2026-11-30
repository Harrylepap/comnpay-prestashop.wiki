# Modes de paiement

Le module propose trois façons d'encaisser. Le mode se choisit dans la section **Types de paiement** de la [configuration](Configuration).

| Mode | Quand la carte est débitée | État de la commande |
|---|---|---|
| Débit immédiat | à la commande | Paiement accepté |
| Pré-autorisation | quand vous encaissez | Paiement autorisé, à encaisser |
| Paiement en 3 fois | un tiers à la commande, puis deux échéances mensuelles | Payé en 3 fois, échéances en cours |

## Débit immédiat

C'est le mode par défaut. Le client paie, la commande est créée à l'état payé.

## Pré-autorisation

Réglez « Encaissement » sur **Pré-autorisation, encaissement manuel**.

La carte du client est autorisée à la commande, mais pas débitée. La commande prend l'état « Paiement autorisé, à encaisser (ComNpay) ». Le client est prévenu par e-mail que sa carte sera débitée à l'expédition.

Vous agissez ensuite depuis l'encart **ComNpay** de la fiche commande :

- **Encaisser** tout ou partie du montant autorisé : la commande passe à l'état payé. Après un encaissement partiel, le paiement enregistré sur la commande est le montant réellement encaissé, et PrestaShop signale l'écart avec le total de la commande (à partir de la version 0.7.5) ;
- **Annuler la pré-autorisation** : le client n'est pas débité, la commande est annulée.

Les trois points suivants valent à partir de la version 0.7.5.

- **Chaque action demande une confirmation**, dans une fenêtre qui rappelle le client, la commande et le montant. Elle est irréversible.
- **Le reliquat est perdu.** Si vous encaissez une partie du montant, le reste est libéré : il ne pourra plus être encaissé.
- **Une pré-autorisation expire.** Au bout de quelques jours, la carte ne peut plus être débitée. Le module vous envoie une alerte par e-mail pour chaque commande restée en attente au-delà du délai réglé (5 jours par défaut). Demandez la durée exacte de validité à ComNpay.

Si vous encaissez ou annulez depuis l'espace marchand ComNpay plutôt que depuis PrestaShop, la [tâche planifiée](Rattrapage-et-tache-planifiee) met la commande à jour dans l'heure. Le lien **Vérifier** de **Paiement → Transactions ComNpay** le fait tout de suite.

## Paiement en 3 fois

Activez « Proposer le paiement en 3 fois ». Ce mode doit aussi être ouvert sur votre contrat ComNpay.

Il apparaît à vos clients comme un moyen de paiement distinct, uniquement quand le panier est dans la fourchette que vous fixez. ComNpay le refuse en dessous de 50 € : le module ne le propose jamais sous ce montant.

### Ce qui se passe à la commande

- ComNpay présente l'échéancier au client sur sa page de paiement.
- Seule la première échéance est débitée.
- La commande est créée pour son montant total, à l'état « Payé en 3 fois, échéances en cours (ComNpay) ». Cet état compte comme un paiement : la commande est facturable.
- Le client reçoit par e-mail les dates et les montants de ses trois échéances.

### Le suivi des échéances

Le module relit l'échéancier chez ComNpay quand une échéance arrive à sa date. Il s'affiche dans l'encart ComNpay de la fiche commande.

- Quand la dernière échéance est débitée, la commande passe à l'état payé.
- Si une échéance est refusée par la banque, vous recevez un e-mail et le tableau de bord le signale. Le module ne change pas l'état de la commande : la marchandise est en général déjà partie.

Ce suivi repose sur la [tâche planifiée](Rattrapage-et-tache-planifiee).

### À savoir

- La carte du client doit rester valide jusqu'à la dernière échéance, sinon ComNpay refuse le paiement.
- Sur le tableau de bord, le « montant encaissé » d'un paiement en 3 fois ne compte que les échéances réellement débitées.
