# Installation

## Installer

1. Téléchargez **`comnpay.zip`** depuis la [dernière version](https://github.com/Harrylepap/comnpay-prestashop/releases/latest).
2. Dans le back-office PrestaShop, ouvrez **Modules → Gestionnaire de modules**, cliquez sur **Installer un module** et déposez le fichier.
3. Cliquez sur **Configurer**, puis suivez la page [Configuration](Configuration).

> **N'utilisez pas le bouton « Code → Download ZIP » de GitHub.** Son archive porte le nom de la branche, et PrestaShop refuse un module dont le dossier ne s'appelle pas `comnpay`. Le bon fichier est toujours `comnpay.zip`, joint à chaque version.

## Déclarer votre boutique chez ComNpay

Cette étape est indispensable. ComNpay n'envoie ses notifications de paiement qu'aux domaines que vous avez déclarés. Sans elle, aucune notification n'arrive à votre boutique.

1. Connectez-vous à votre espace marchand ComNpay.
2. Ouvrez **Paramétrage → Mes URLs**.
3. Dans **Autoriser un domaine pour IPN**, saisissez le domaine de votre boutique, sans `https://` (par exemple `www.maboutique.fr`), puis cliquez sur **Ajouter le domaine**.

La déclaration se fait séparément en homologation et en production : chaque environnement a son propre espace marchand.

Le même écran affiche l'**historique des appels d'IPN**, avec le code de réponse de chaque notification. Un code `200 (OK)` signifie que votre boutique l'a bien reçue.

## Ce que l'installation ajoute

- Un moyen de paiement, proposé à vos clients dès que le module est configuré.
- Trois écrans dans le menu **Paiement** : Tableau de bord ComNpay, Transactions ComNpay, Journaux ComNpay.
- Un encart **ComNpay** sur la fiche de chaque commande payée par ce module.
- Deux états de commande : « Paiement autorisé, à encaisser (ComNpay) » et « Payé en 3 fois, échéances en cours (ComNpay) ».

## Tester une version avant sa sortie

Les versions marquées « Pre-release » dans la [liste des versions](https://github.com/Harrylepap/comnpay-prestashop/releases) sont des release candidates, par exemple `v0.7.3-rc.1`. Elles s'installent de la même façon, sur une boutique de test. Elles ne sont pas destinées à une boutique en production.
