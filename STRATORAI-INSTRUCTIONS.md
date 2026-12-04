# Consignes StratorAI — fonds d'écran EmeraCraft

Objectif : remplacer les dégradés actuels par de vrais paysages voxel, en gardant le thème vert émeraude / noir.

## Images dont le fichier direct a été ouvert

### Prairie voxel
Page CC0 : https://www.summerengine.com/asset-store/rolling-plains-grasslands-ec8e660f

URL image directe :
https://res.cloudinary.com/dol86wsz1/image/upload/c_limit,w_1600,f_auto,q_auto:good/v1792108011/summer_art/img-a7493e50-8d4f-466e-9c4b-a6edf4b5eed1-1792108010808-0_1792108010808_o97u5xrf.png

### Caverne de cristaux
Page CC0 : https://www.summerengine.com/asset-store/crystal-cavern-underground-85a9afa8

URL image directe :
https://res.cloudinary.com/dol86wsz1/image/upload/c_limit,w_1600,f_auto,q_auto:good/v1792000977/summer_art/img-7cd91fb4-04d0-4848-b8fe-cee2e39f0281-1792000977613-0_1792000977613_4bpery90.png

## Intégration demandée

1. Tester les deux URL en HTTPS depuis le site avant de les appliquer.
2. Si elles répondent correctement, les utiliser comme fonds distants CSS avec `background-image`, `background-size: cover` et un cadrage `background-position: center`.
3. Répartition proposée :
   - Accueil : prairie voxel.
   - Boutique : caverne de cristaux.
   - Espace joueurs : prairie voxel, cadrage différent.
   - Classement : caverne de cristaux, cadrage différent.
   - Wiki : prairie voxel, cadrage différent.
4. Garder une superposition sombre légère pour la lisibilité du texte, sans masquer le paysage.
5. Conserver les couleurs vert émeraude / noir, les cartes, le menu mobile et les animations existantes.
6. Prévoir un fond de secours si une URL externe ne charge pas.
7. Ne pas inventer de fichiers locaux `/img/*.webp` : aucun fichier binaire n'est actuellement présent dans l'hébergement.
8. Après modification, vérifier chaque page en HTTPS sur ordinateur et mobile, et confirmer que les images chargent réellement.

Important : le téléchargement des fichiers binaires n'a pas encore été possible depuis l'environnement de préparation. Ces liens sont des images distantes ; ils ne sont pas des fichiers hébergés dans le dossier `/img/`.
