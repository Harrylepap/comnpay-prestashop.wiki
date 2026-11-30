# Configuration

Tout se règle dans **Modules → ComNpay → Configurer**.

## Mise en service

1. **Homologation** : saisissez votre numéro de TPE et votre clé secrète de test, puis enregistrez. Le paiement apparaît alors à l'étape de paiement de votre boutique.
2. Faites un paiement d'essai avec une [carte de test ComNpay](https://docs.comnpay.com/psp.html).
3. **Production** : saisissez votre numéro de TPE et votre clé secrète réels.
4. **Général** : passez « Environnement actif » sur **Production**.

Tant que le numéro de TPE et la clé de l'environnement actif ne sont pas renseignés, le module ne propose aucun paiement à vos clients.

Mettez aussi en place la [tâche planifiée](Rattrapage-et-tache-planifiee) : elle est recommandée.

## Les réglages, section par section

### Général

| Réglage | Rôle |
|---|---|
| Environnement actif | Homologation (test) ou Production |
| Libellé affiché au client | nom du moyen de paiement, dans chaque langue de la boutique |
| État de la commande payée | état donné à une commande dont le paiement est accepté |

### Types de paiement

Voir [Modes de paiement](Modes-de-paiement).

| Réglage | Rôle |
|---|---|
| Encaissement | débit immédiat, ou pré-autorisation avec encaissement manuel |
| État de la commande pré-autorisée | état d'une commande autorisée mais pas encore encaissée |
| Proposer le paiement en 3 fois | ajoute un second moyen de paiement |
| Libellé, panier minimal et maximal du 3 fois | le minimum ne peut pas être inférieur à 50 € |
| État de la commande payée en 3 fois | appliqué tant que des échéances restent dues |
| Transmettre les données du client à ComNpay | nom, e-mail, adresses, ancienneté du compte |

Les données du client allègent l'authentification 3-D Secure, préremplissent la page du paiement en 3 fois et permettent à ComNpay de relancer par e-mail un paiement non abouti.

### Remboursements et encaissements

Voir [Remboursement](Remboursement).

| Réglage | Rôle |
|---|---|
| État de la commande intégralement remboursée | appliqué quand tout le montant payé est remboursé |
| Rembourser via ComNpay lors d'un remboursement PrestaShop | recrédite le client quand vous créez un avoir |
| Profils autorisés à rembourser et à encaisser | aucune sélection = tous les profils ayant accès aux transactions |
| Alerter pour une pré-autorisation non encaissée après | nombre de jours avant l'alerte par e-mail ; 0 = aucune alerte (à partir de la version 0.7.5) |
| Plafond par remboursement | 0 = pas de plafond |

Le SuperAdmin n'est ni filtré ni plafonné.

### E-mails

Voir [E-mails](E-mails).

### Homologation et Production

Pour chaque environnement : numéro de TPE, clé secrète, adresse de la page de paiement, adresse de l'API. Les deux adresses ne se modifient que sur indication d'Afone Paiement.

Un champ clé secrète laissé vide conserve la clé déjà enregistrée. La clé n'est jamais renvoyée au navigateur ni écrite dans les journaux.

Le réglage « Simuler la notification (IPN) » sert aux développeurs, en homologation uniquement. Ne l'activez jamais sur une boutique ouverte au public : un client pourrait obtenir une commande sans payer. Il se désactive de lui-même quand vous passez en production.

Le réglage « Adresse publique de notification (IPN) » sert lui aussi aux développeurs, en homologation uniquement. Il fait annoncer à ComNpay une autre adresse que celle de la boutique, quand celle-ci n'est pas joignable depuis Internet : voir [Ma boutique est en local](Questions-frequentes#ma-boutique-est-en-local-comnpay-ne-peut-pas-la-joindre). Il est ignoré en production. Disponible à partir de la version 0.7.4.

### Journalisation

Niveau minimal des messages conservés et durée de conservation en jours (0 = conservation illimitée).
