# Mes papiers

Prototype web local-first inspiré du cahier des charges du 15 décembre 2026. Interface en français, responsive et installable comme application web (PWA).

## Démarrer

Le service worker et l’installation PWA nécessitent `localhost` ou HTTPS. Depuis ce dossier, lancer par exemple :

```bash
python -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000`. Les navigateurs récents sur téléphone permettent aussi l’installation depuis le menu du navigateur. Les documents et profils d’exemple sont enregistrés séparément dans le stockage local du navigateur ; « Supprimer tous mes documents » réinitialise ces données.

## Fonctions de cette version

- Accueil avec indicateurs, documents récemment ajoutés et échéances proches.
- Ajout de photos et PDF, classement, attribution à un proche, date d’échéance et durée de conservation.
- Suggestions de catégorie et de titre à partir du nom de fichier. Ce prototype ne réalise pas d’OCR.
- Liste de documents, recherche par mots, filtres par personne et catégorie, fiche détaillée, modification et suppression.
- Échéancier, profils familiaux, export des données JSON et partage natif du fichier sur les navigateurs compatibles.
- PWA, cache des fichiers de l’application et consultation hors ligne une fois la page chargée.
- Demande de notifications du navigateur ; les rappels planifiés à J-90/J-30/J-7 ne sont pas encore implémentés.

## Limites de sécurité à traiter avant tout usage réel

Cette livraison est un prototype front-end sans compte, backend ni synchronisation. Les données restent dans le stockage du navigateur sur l’appareil. Le contenu n’est pas chiffré par l’application ; le PIN est un simple verrou d’écran de démonstration et ne doit pas être considéré comme un mécanisme de sécurité. Le stockage navigateur a une capacité limitée, en particulier pour les fichiers. Ne pas y placer de documents sensibles en production.

Un lancement réel nécessite notamment une authentification, un chiffrement de bout en bout ou une architecture validée, des sauvegardes/export-restauration fiables, des rappels planifiés, l’OCR local, un hébergement adapté en UE, et la validation RGPD/HDS mentionnée dans le cahier des charges. Aucun document de santé ne devrait être téléversé sans décision explicite sur ce point.

Le « système prompte / instructions du projet Claude » contenu dans le cahier des charges décrit un outil tiers et sert de consigne à cet outil. Il ne fait pas partie des fonctions métier de l’application web et n’a donc pas été exécuté.
