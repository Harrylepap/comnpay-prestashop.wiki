# Questions fréquentes

## Le moyen de paiement n'apparaît pas sur ma boutique

Vérifiez dans l'ordre :

1. Le numéro de TPE et la clé secrète de l'**environnement actif** sont renseignés. Un bandeau le signale en haut de la page de configuration.
2. La devise du panier est autorisée pour le module (**Paiement → Préférences**).
3. Le pays et le groupe du client sont autorisés pour le module, au même endroit.

## Le paiement en 3 fois n'apparaît pas

Il n'est proposé que si le panier est dans la fourchette configurée, et jamais en dessous de 50 €. Vérifiez aussi le « Panier maximal pour le 3 fois ».

## Un client a payé mais je n'ai pas de commande

Ouvrez **Paiement → Transactions ComNpay**, retrouvez la transaction et cliquez sur **Vérifier**. Le module interroge ComNpay et crée la commande si le paiement est bien accepté.

Pour que cela se fasse sans vous, mettez en place la [tâche planifiée](Rattrapage-et-tache-planifiee).

## Les notifications de ComNpay n'arrivent pas

Ouvrez **Paramétrage → Mes URLs** dans votre espace marchand ComNpay et regardez l'historique des appels d'IPN.

- **Code `403 (Forbidden)`** : le domaine de votre boutique n'est pas déclaré. Ajoutez-le dans « Autoriser un domaine pour IPN », comme indiqué à l'[installation](Installation).
- **Aucune ligne, ou un autre code d'erreur** : votre boutique est injoignable depuis Internet, ou un pare-feu bloque l'appel.

En attendant, le module rattrape les paiements en interrogeant lui-même ComNpay : voir [Rattrapage et tâche planifiée](Rattrapage-et-tache-planifiee).

## Comment essayer le 3-D Secure en homologation ?

En homologation, un paiement strictement inférieur à 30 € ne demande jamais d'authentification. À partir de 30 €, elle dépend de la carte de test :

| Cas | Carte |
|---|---|
| Authentification avec saisie d'un code (le code est `1234`) | `5306889942833340` |
| Authentification sans saisie | `5512459816707530` |

Ces cartes viennent de la [documentation de ComNpay](https://docs.comnpay.com/api.html), qui fait foi.

## ComNpay refuse un remboursement avec « Solde journalier insuffisant »

Votre TPE doit avoir encaissé dans la journée de quoi couvrir le remboursement. Réessayez après un encaissement. Voir [Remboursement](Remboursement).

## ComNpay refuse un paiement en 3 fois

Deux causes fréquentes : un panier inférieur à 50 €, ou une carte qui expire avant la dernière échéance.

## Ma boutique est en local, ComNpay ne peut pas la joindre

Ce n'est pas bloquant. La notification n'arrivera pas, mais le module vérifie le paiement auprès de ComNpay au retour du client et crée la commande.

Pour recevoir quand même les notifications sur votre poste, ouvrez la boutique par un tunnel Cloudflare jetable. Il ne demande ni compte ni nom de domaine.

1. Installez [`cloudflared`](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/).
2. Lancez le tunnel vers votre boutique, en adaptant le port :
   ```
   cloudflared tunnel --url http://localhost:8080
   ```
   La commande affiche une adresse de la forme `https://quelques-mots-au-hasard.trycloudflare.com`.
3. Faites de cette adresse celle de la boutique : dans **Paramètres de la boutique → Trafic et SEO**, saisissez le domaine du tunnel dans « Domaine de la boutique » et « Domaine SSL », puis activez le SSL dans **Paramètres de la boutique → Paramètres généraux**. Naviguez ensuite sur la boutique par cette adresse.
4. Autorisez ce domaine chez ComNpay : **Paramétrage → Mes URLs → Autoriser un domaine pour IPN**, sans `https://`. Voir [Installation](Installation).

Le module annonce à ComNpay l'adresse de la boutique : c'est pourquoi l'étape 3 est nécessaire. Sans elle, il annoncerait `localhost`, que ComNpay refuse.

L'adresse change à chaque démarrage du tunnel. Il faut alors reprendre les étapes 3 et 4, et supprimer l'ancien domaine chez ComNpay. Tant que le tunnel tourne, votre boutique locale est joignable depuis Internet : arrêtez-le à la fin de vos essais, et remettez `localhost` comme domaine de la boutique.

## La clé secrète est-elle protégée ?

Elle est enregistrée dans la configuration de PrestaShop. Elle n'est jamais renvoyée au navigateur ni écrite dans les journaux, et un champ laissé vide conserve la clé déjà enregistrée.

## Ce que le module ne fait pas

- Paiement en un clic (carte enregistrée).
- Abonnement.

## Ce qui n'a jamais été essayé

Multiboutique, plusieurs devises, PrestaShop 9.

## Je veux modifier le module

Le développement se fait dans la branche [`outillage`](https://github.com/Harrylepap/comnpay-prestashop/tree/outillage) du dépôt, qui porte le module, ses tests et un environnement Docker. Le parcours d'une modification est décrit dans son fichier [CONTRIBUTING.md](https://github.com/Harrylepap/comnpay-prestashop/blob/outillage/CONTRIBUTING.md).
