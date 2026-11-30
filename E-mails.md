# E-mails

Le module envoie deux familles de messages. Chacune se désactive dans la section **E-mails** de la [configuration](Configuration).

Un message donné n'est jamais envoyé deux fois, et un échec d'envoi n'interrompt jamais un paiement.

## Alertes au commerçant

Elles partent à l'adresse e-mail de la boutique, ou à l'« Adresse des alertes » si vous en indiquez une.

| Alerte | Déclencheur | Que faire |
|---|---|---|
| Échéance de paiement en 3 fois en échec | une échéance présentée à la banque est refusée | ComNpay peut la représenter ; sinon, recouvrez le montant auprès du client |
| Paiement d'un montant inattendu | ComNpay a encaissé un autre montant que celui de la commande | vérifiez dans le back-office ComNpay et traitez à la main |
| Paiement accepté mais commande non créée | PrestaShop n'a pas pu créer la commande | le module réessaie ; si le problème persiste, créez la commande à la main |
| Remboursement à vérifier | ComNpay n'a pas répondu clairement | vérifiez chez ComNpay, puis indiquez le résultat sur la fiche commande |
| Pré-autorisation en attente d'encaissement | une commande est autorisée depuis plus de jours que le délai réglé, sans encaissement ni annulation | encaissez-la ou annulez-la avant que l'autorisation n'expire |
| Avoir créé mais client non remboursé | un avoir PrestaShop n'a pas pu être remboursé par ComNpay | remboursez depuis l'encart ComNpay |

Un paiement simplement abandonné par le client ne déclenche pas d'alerte : c'est le cas courant, pas un incident.

## Messages au client

Ils s'ajoutent à la confirmation de commande de PrestaShop et sont envoyés dans la langue de la commande, en français ou en anglais.

| Message | Quand |
|---|---|
| Paiement autorisé | après une pré-autorisation : la carte est autorisée et sera débitée à l'expédition |
| Votre paiement en 3 fois | après un paiement en 3 fois : dates et montants des trois échéances |

Les autres étapes sont couvertes par les e-mails habituels de PrestaShop : paiement accepté, commande annulée, commande remboursée.
