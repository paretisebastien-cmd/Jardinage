# Mon potager

Application web de jardinage en un seul fichier (`index.html`), sans installation ni serveur.

## Fonctions

- **Ma terre** : tests d'analyse du sol (bocal, pH, vers de terre, structure), note de fertilité, conseils d'amélioration, suivi du pH dans le temps.
- **Plan et rotation** : potager rectangulaire réglable (longueur, largeur, nombre de rangs), plusieurs légumes par rang, conseils d'associations, rotation sur 4 ans.
- **Arrosage** : besoin en eau sur 7 jours à partir de la météo saisie.
- **Permaculture** : associations de cultures et bonnes pratiques.
- **Récoltes** : journal des récoltes, totaux par culture et par année.
- **Fiches culture** : 34 légumes (semis, récolte, espacement, points d'attention).
- **Diagnostic** : causes probables et remèdes selon le symptôme.
- **Paramètres** : export et import des données (fichier `.json`).

## Publier sur GitHub Pages

1. Créez un dépôt et ajoutez `index.html` et `README.md` à la racine.
2. Dans **Settings > Pages**, choisissez la branche `main` et le dossier `/ (root)`.
3. Le site est accessible à l'adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

## Données

Les données (plan, récoltes, pH) sont enregistrées dans le navigateur de l'appareil (`localStorage`). Elles ne sont ni envoyées ni partagées. Pour ne rien perdre ou changer d'appareil, utilisez **Paramètres > Exporter**, puis **Importer** sur l'autre appareil.

## Remarques

- Les besoins en eau sont une estimation (formule de Hargreaves ajustée), à vérifier par un test du doigt à 5 cm de profondeur.
- Les calendriers de semis sont adaptés à un climat océanique tempéré (Bretagne).
- La police est chargée depuis Google Fonts ; hors connexion, une police système la remplace.
