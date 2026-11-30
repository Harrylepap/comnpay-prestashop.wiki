# Rattrapage et tâche planifiée

## Le problème que règle le rattrapage

Quand un client paie, ComNpay prévient votre boutique par une notification. C'est elle qui crée la commande.

Si cette notification n'arrive pas (boutique injoignable, pare-feu, incident), le client est débité et rien n'apparaît dans PrestaShop. Le module ne s'en remet donc pas à elle seule : il interroge lui-même ComNpay pour connaître le sort du paiement, puis crée la commande.

## Quand la vérification a lieu

- **Au retour du client** sur votre boutique, s'il revient avant la notification.
- **Par la tâche planifiée**, pour tous les paiements restés sans réponse.
- **À la main**, avec le bouton **Vérifier** d'une transaction ou celui du tableau de bord.

## Mettre en place la tâche planifiée

La page de configuration du module affiche une **URL de rattrapage**. Faites-la appeler toutes les 5 à 15 minutes par une tâche planifiée de votre hébergement :

```
*/10 * * * * curl -s "https://votre-boutique.example/module/comnpay/cron?token=…" > /dev/null
```

L'URL contient un jeton propre à votre boutique : ne la publiez pas.

La tâche fait deux choses :

- elle vérifie les paiements sans réponse depuis plus de 10 minutes et moins de 7 jours ;
- elle relit les échéances des paiements en 3 fois arrivées à leur date.

Sans elle, ces vérifications ne se font qu'au retour du client ou à la main, et les échéances ne sont pas suivies.

## Ce que décide le module

| Ce que ComNpay connaît du paiement | Résultat |
|---|---|
| un débit accepté du bon montant | la commande est créée |
| un débit accepté d'un autre montant | aucune commande ; la transaction passe en erreur et vous recevez un e-mail |
| seulement des refus, depuis plus de 30 minutes | paiement refusé |
| une opération encore en cours | le module attend |
| rien, depuis moins de 24 heures | le module attend |
| rien, depuis plus de 24 heures | paiement abandonné |

Un refus n'est définitif qu'après 30 minutes, parce que le client peut retenter sur la même page de paiement.

## Les états d'une transaction

| État | Sens |
|---|---|
| `pending` | le client est parti payer, pas encore de réponse |
| `paid` | payé, commande créée |
| `authorized` | pré-autorisation acceptée, à encaisser |
| `refused` | refusé par ComNpay |
| `abandoned` | aucune trace chez ComNpay après 24 heures |
| `cancelled` | pré-autorisation annulée |
| `error` | montant incohérent, à traiter à la main |
