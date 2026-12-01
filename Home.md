# ComNpay pour PrestaShop

Module de paiement par carte bancaire [ComNpay](https://www.comnpay.com) (Afone Paiement) pour PrestaShop 8 et 9.

Vos clients paient sur la page sécurisée de ComNpay ; vous suivez, encaissez et remboursez depuis votre back-office PrestaShop.

## Par où commencer

| Vous voulez… | Page |
|---|---|
| installer le module | [Installation](Installation) |
| le régler et passer en production | [Configuration](Configuration) |
| choisir entre débit immédiat, pré-autorisation et paiement en 3 fois | [Modes de paiement](Modes-de-paiement) |
| rembourser un client | [Remboursement](Remboursement) |
| suivre vos paiements | [Suivi des paiements](Suivi-des-paiements) |
| comprendre ce qui se passe quand ComNpay ne prévient pas la boutique | [Rattrapage et tâche planifiée](Rattrapage-et-tache-planifiee) |
| savoir quels e-mails le module envoie | [E-mails](E-mails) |
| mettre à jour ou désinstaller | [Mise à jour et désinstallation](Mise-a-jour-et-desinstallation) |
| une réponse rapide | [Questions fréquentes](Questions-frequentes) |

## Ce que fait le module

- **Paiement par carte** sur la page hébergée ComNpay, avec authentification 3-D Secure.
- **Trois modes d'encaissement** : débit immédiat, pré-autorisation, paiement en 3 fois.
- **Remboursement** total ou partiel depuis la fiche commande, y compris lors d'un avoir PrestaShop.
- **Rattrapage automatique** : si la notification de ComNpay n'arrive pas, le module va chercher lui-même le résultat du paiement.
- **Suivi des échéances** du paiement en 3 fois.
- **Tableau de bord** : montants encaissés, remboursés, taux d'acceptation, paiements à surveiller.
- **Alertes par e-mail** quand un paiement demande votre attention.
- **Journal** de tous les échanges avec ComNpay, données sensibles masquées.
- Interface en **français** et en **anglais**.

## Prérequis

- PrestaShop 8 ou 9 (PrestaShop 9 à partir de la version 0.7.6 du module). PrestaShop 1.7 n'est pas pris en charge.
- PHP 8.1 à 8.4.
- Une boutique qui vend en **euros** : ComNpay n'encaisse dans aucune autre devise.
- Un contrat ComNpay : un numéro de TPE et sa clé secrète. Pour vos essais, un compte d'homologation se crée sur [homologation.comnpay.com](https://homologation.comnpay.com/inscription.html).

## Licence

Module libre et gratuit, publié sous [Academic Free License 3.0](https://github.com/Harrylepap/comnpay-prestashop/blob/main/LICENSE), sans garantie. C'est un projet bénévole et indépendant, maintenu par Bako Harry Rakotondratompo. ComNpay est une marque d'Afone Paiement.
