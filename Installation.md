# Installation

## Installer

1. Téléchargez **`comnpay.zip`** depuis la [dernière version](https://github.com/Harrylepap/comnpay-prestashop/releases/latest).
2. Dans le back-office PrestaShop, ouvrez **Modules → Gestionnaire de modules**, cliquez sur **Installer un module** et déposez le fichier.
3. Cliquez sur **Configurer**, puis suivez la page [Configuration](Configuration).

> **N'utilisez pas le bouton « Code → Download ZIP » de GitHub.** Son archive porte le nom de la branche, et PrestaShop refuse un module dont le dossier ne s'appelle pas `comnpay`. Le bon fichier est toujours `comnpay.zip`, joint à chaque version.

## Vérifier que ComNpay joint votre boutique

À chaque paiement, ComNpay prévient votre boutique par une notification. Votre boutique doit donc être joignable depuis Internet, en HTTPS.

Pour le vérifier, connectez-vous à votre espace marchand ComNpay et ouvrez **Paramétrage → Mes URLs**. L'**historique des appels d'IPN** y donne le code de réponse de chaque notification :

- `200 (OK)` : votre boutique l'a bien reçue ;
- `403 (Forbidden)` : ComNpay a refusé d'appeler l'adresse. C'est le cas d'une boutique installée sur un poste local (`localhost`).

Le même écran permet d'« Autoriser un domaine pour IPN ». Lors de nos essais en homologation, les notifications sont arrivées sur un domaine public qui n'y était pas déclaré : cette déclaration ne semble donc pas nécessaire. Si vos notifications restent en `403` alors que votre boutique est publique, déclarez-y son domaine et interrogez le support de ComNpay.

## Ce que l'installation ajoute

- Un moyen de paiement, proposé à vos clients dès que le module est configuré.
- Trois écrans dans le menu **Paiement** : Tableau de bord ComNpay, Transactions ComNpay, Journaux ComNpay.
- Un encart **ComNpay** sur la fiche de chaque commande payée par ce module.
- Deux états de commande : « Paiement autorisé, à encaisser (ComNpay) » et « Payé en 3 fois, échéances en cours (ComNpay) ».

## Tester une version avant sa sortie

Les versions marquées « Pre-release » dans la [liste des versions](https://github.com/Harrylepap/comnpay-prestashop/releases) sont des release candidates, par exemple `v0.7.3-rc.1`. Elles s'installent de la même façon, sur une boutique de test. Elles ne sont pas destinées à une boutique en production.
