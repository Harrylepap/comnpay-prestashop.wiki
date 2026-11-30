# Remboursement

## Rembourser depuis la fiche commande

1. Ouvrez la commande dans **Commandes → Commandes**.
2. En bas de la page, dans l'encart **ComNpay**, cliquez sur **Rembourser via ComNpay**.
3. Vérifiez le récapitulatif : client, commande, montant payé, déjà remboursé.
4. Saisissez le montant, choisissez un motif, puis validez. Le bouton reprend le montant et le nom du client.

Le motif est obligatoire et conservé avec le remboursement. Il n'est pas transmis à ComNpay.

## Les règles

- **Remboursement partiel** : plusieurs remboursements sont possibles, tant que leur total ne dépasse pas le montant payé.
- **Remboursement total** : la commande passe à l'état choisi dans la configuration (« Remboursé » par défaut).
- **Double clic** : une demande soumise deux fois n'est envoyée qu'une fois.
- **Paiement en 3 fois** : seules les échéances déjà débitées sont remboursables. Un remboursement n'annule pas les échéances à venir ; pour les arrêter, annulez le dossier dans le back-office ComNpay.

## Quand ComNpay refuse

Le motif du refus s'affiche dans l'encart, avec son code. Les plus courants :

| Code | Motif | Explication |
|---|---|---|
| 261 | Montant du recrédit invalide | le montant dépasse ce qui a été débité |
| 263 | Solde journalier insuffisant | votre TPE doit avoir encaissé dans la journée de quoi couvrir le remboursement |
| 264 | Délai de recrédit dépassé | le paiement est trop ancien |

## Remboursement « à vérifier »

Si ComNpay ne répond pas clairement, le module ne sait pas si le client a été remboursé. Le remboursement est alors marqué **À vérifier**, vous recevez un e-mail, et son montant reste réservé pour éviter un double remboursement.

Vérifiez dans le back-office ComNpay, puis indiquez le résultat dans l'encart : « Il a été effectué » ou « Il n'a pas été effectué ».

## Remboursement lors d'un avoir PrestaShop

Avec le réglage « Rembourser via ComNpay lors d'un remboursement PrestaShop », créer un avoir (remboursement partiel ou retour produit) recrédite le même montant sur la carte du client. PrestaShop gère l'avoir et la remise en stock.

- Rien n'est recrédité si l'avoir donne lieu à un bon de réduction.
- Si ComNpay refuse, l'avoir existe quand même : un message d'erreur et un e-mail vous le signalent, et vous remboursez depuis l'encart.

Sans ce réglage, un remboursement fait dans l'encart ComNpay ne crée pas d'avoir et ne remet rien en stock.

## Qui peut rembourser

Par défaut, tout employé ayant le droit de modification sur les transactions ComNpay. Vous pouvez limiter l'action à certains profils et fixer un plafond par opération, dans la section **Remboursements et encaissements** de la [configuration](Configuration).

## Remboursements faits ailleurs

Un remboursement saisi directement dans le back-office ComNpay est repris par le module à la prochaine [vérification](Rattrapage-et-tache-planifiee) de la transaction.
