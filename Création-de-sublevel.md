Les sublevels permettent de compartimenter un Level. Comme si vous aviez des groupes dans votre outliner (maya, ou autres). Avec l'aide de Git, ils permettent de travailler à plusieurs sur un même Level.

Les sublevels sont en fait d'autres Levels intégrés au _Persistent Level_ (celui qui est Root).

## Usage

Il est idéal sur un Level d'avoir au moins un sublevel pour les lights. Dans votre cas, créez autant de sublevels qu'il en faut pour travailler a plusieurs et éviter les conflits.

## Comment en créer ?

1. Afficher la fenêtre
<img width="464" height="370" alt="image" src="https://github.com/user-attachments/assets/7a5b2505-11ed-44fd-a19c-f3cddde51ac9" />

2. Créer le sublevel
<img width="677" height="472" alt="image" src="https://github.com/user-attachments/assets/8fee5777-5019-4a02-a6a0-ba5b0c057fd5" />

3. Sélectionner _Empty_

4. Le nommer puis le ranger au bon endroit.

## Comment les utiliser ?

 - Double cliquer sur un sublevel pour le sélectionner et ajouter les nouvraux éléments dans celui-ci.
 - Pour changer un élément de sublevel, se placer dans le sublevel de départ, sélectionner les éléments, clic droit sur le sublevel d'arrivée, puis `Move Selected Actors To Level`