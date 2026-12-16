# Contribuer une recette Ender

1. Créer vendor/package/version/manifest.json dans ce projet, avec une version X.Y.Z.
2. Déclarer les packages requis et leurs contraintes Composer ; ne pas installer de dépendance dans un script.
3. Décrire les réglages dans configuration avec des chemins de document. Toute configuration doit utiliser le stockage choisi, jamais un fichier PHP généré.
4. Placer les ressources facultatives sous files et déclarer leurs destinations autorisées dans files.
5. Vérifier le [schéma JSON](https://github.com/Galactic-Shrine/Php-Ender-Recipes/blob/main/recipe.schema.json), puis tester le plan, l'application, une seconde application et le retrait dans une application temporaire.
6. Vérifier les conflits avec une valeur ou un fichier déjà modifié. Le retrait doit conserver les éléments préexistants et refuser d'effacer les modifications de l'utilisateur.
7. Ne pas inclure de secret, données privées, dépendances vendor ou contenu généré var.

Les recettes distribuent des fichiers de données. Mettre à jour l’index SHA-256 en suivant le guide des recettes. Conserver les versions déjà diffusées pour permettre aux installations épinglées de les rejouer. Composer contrôle la provenance du package de catalogue. L’option `--allow-contrib` et la politique dans `extra.ender-recipes` expriment l’autorisation du projet.

Le guide des recettes (`Php-Ender-Documentation/RECIPES.md`) décrit les limites de transaction entre fichiers et stockage ainsi que les opérations prises en charge. Pour signaler une vulnérabilité, suivez la [procédure de signalement privé](SECURITY.md).
