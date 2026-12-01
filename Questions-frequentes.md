# Questions fréquentes

## Le moyen de paiement n'apparaît pas sur ma boutique

Vérifiez dans l'ordre :

1. Le numéro de TPE et la clé secrète de l'**environnement actif** sont renseignés. Un bandeau le signale en haut de la page de configuration.
2. Le panier est en **euros**. ComNpay n'encaisse dans aucune autre devise : pour un panier en dollars ou en livres, le moyen de paiement n'est pas proposé. L'euro doit aussi être autorisé pour le module (**Paiement → Préférences**).
3. Le pays et le groupe du client sont autorisés pour le module, au même endroit.

## Le paiement en 3 fois n'apparaît pas

Il n'est proposé que si le panier est dans la fourchette configurée, et jamais en dessous de 50 €. Vérifiez aussi le « Panier maximal pour le 3 fois ».

## Un client a payé mais je n'ai pas de commande

Ouvrez **Paiement → Transactions ComNpay**, retrouvez la transaction et cliquez sur **Vérifier**. Le module interroge ComNpay et crée la commande si le paiement est bien accepté.

Pour que cela se fasse sans vous, mettez en place la [tâche planifiée](Rattrapage-et-tache-planifiee).

## Les notifications de ComNpay n'arrivent pas

Ouvrez **Paramétrage → Mes URLs** dans votre espace marchand ComNpay et regardez l'historique des appels d'IPN.

- **Code `403 (Forbidden)`** : ComNpay a refusé d'appeler l'adresse. C'est le cas d'une boutique en local (`localhost`) : voir la question suivante sur les boutiques locales. Si votre boutique est publique, déclarez son domaine dans « Autoriser un domaine pour IPN » et interrogez le support de ComNpay.
- **Aucune ligne, ou un autre code d'erreur** : votre boutique est injoignable depuis Internet, ou un pare-feu bloque l'appel.

En attendant, le module rattrape les paiements en interrogeant lui-même ComNpay : voir [Rattrapage et tâche planifiée](Rattrapage-et-tache-planifiee).

## Comment essayer le 3-D Secure en homologation ?

En homologation, l'authentification dépend de la carte de test :

| Cas | Carte |
|---|---|
| Authentification avec saisie d'un code (le code est `1234`) | `5306889942833340` |
| Authentification sans saisie | `5512459816707530` |

Ces cartes viennent de la [documentation de ComNpay](https://docs.comnpay.com/api.html), qui fait foi. Elle indique qu'un paiement inférieur à 30 € n'est pas authentifié ; à l'essai, la carte à saisie de code a pourtant demandé l'authentification pour 19,12 €.

ComNpay refuse deux paiements trop rapprochés avec la même carte (« Délai entre transactions porteur trop court », code 313). Laissez passer une minute entre deux essais.

## ComNpay refuse un remboursement avec « Solde journalier insuffisant »

Votre TPE doit avoir encaissé dans la journée de quoi couvrir le remboursement. Réessayez après un encaissement. Voir [Remboursement](Remboursement).

## ComNpay refuse un paiement en 3 fois

Deux causes fréquentes : un panier inférieur à 50 €, ou une carte qui expire avant la dernière échéance.

## Ma boutique est en local, ComNpay ne peut pas la joindre

Ce n'est pas bloquant. La notification n'arrivera pas, mais le module vérifie le paiement auprès de ComNpay au retour du client et crée la commande.

Pour recevoir quand même les notifications sur votre poste, ouvrez la boutique par un tunnel Cloudflare jetable. Il ne demande ni compte ni nom de domaine. Il faut la version 0.7.4 du module, ou une version plus récente.

1. Lancez un tunnel vers votre boutique et relevez son adresse, de la forme `https://quelques-mots-au-hasard.trycloudflare.com`.
2. Dans la configuration du module, section **Homologation**, saisissez cette adresse dans « Adresse publique de notification (IPN) ».
3. Faites un paiement, puis contrôlez dans l'espace marchand ComNpay, **Paramétrage → Mes URLs**, que la notification est en `200 (OK)`. Voir [Installation](Installation).

Le module annonce alors cette adresse à ComNpay à la place de `localhost`. Votre boutique garde son domaine habituel.

Pour l'étape 1, le plus simple est l'environnement Docker de la branche [`outillage`](https://github.com/Harrylepap/comnpay-prestashop/tree/outillage), qui fournit le tunnel tout prêt :

```
docker compose --profile tunnel up -d
docker compose logs tunnel | grep trycloudflare.com
```

Avec votre propre installation, sachez que PrestaShop redirige toute requête arrivée sous un autre domaine que le sien. Un tunnel lancé seul (`cloudflared tunnel --url http://localhost:8080`) ne suffit donc pas : il doit passer par un relais qui présente à PrestaShop le domaine de la boutique dans l'en-tête `Host`. Le fichier `docker-compose.yml` de la branche `outillage` en donne un exemple.

L'adresse change à chaque démarrage du tunnel : reprenez alors l'étape 2. Tant que le tunnel tourne, votre boutique locale est joignable depuis Internet : arrêtez-le à la fin de vos essais et videz le réglage.

## La clé secrète est-elle protégée ?

Elle est enregistrée dans la configuration de PrestaShop. Elle n'est jamais renvoyée au navigateur ni écrite dans les journaux, et un champ laissé vide conserve la clé déjà enregistrée.

## Le module fonctionne-t-il en multiboutique ?

Oui, à partir de la version 0.7.7. Chaque boutique peut avoir son propre numéro de TPE et sa propre clé : sélectionnez la boutique en haut du back-office avant d'ouvrir la configuration du module. Une boutique sans réglage propre reprend ceux saisis pour « toutes les boutiques ».

Les écrans Tableau de bord, Transactions et Journaux montrent les paiements de toutes les boutiques.

## Ce que le module ne fait pas

- Paiement en un clic (carte enregistrée).
- Abonnement.
- Paiement dans une autre devise que l'euro.

## Ce qui n'a jamais été essayé

Un groupe de boutiques qui partage ses commandes, et le tunnel de commande d'une seconde boutique dans un navigateur.

## Je veux modifier le module

Le développement se fait dans la branche [`outillage`](https://github.com/Harrylepap/comnpay-prestashop/tree/outillage) du dépôt, qui porte le module, ses tests et un environnement Docker. Le parcours d'une modification est décrit dans son fichier [CONTRIBUTING.md](https://github.com/Harrylepap/comnpay-prestashop/blob/outillage/CONTRIBUTING.md).
