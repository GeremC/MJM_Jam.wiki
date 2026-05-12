Les AnimMontages permettent de blend des animations, et/ou ajouter des VFX/SFX et bien d'autres.

## Préparer le skeletal mesh (SKM)

> [!WARNING]  
> Ne jamais scale votre SKM dans la scène, son scale doit **TOUJOURS** être a 1.

### Ajout de socket

Un Socket permet de définir (entre autres) une source d'émission. Il sera fixé sur un bone et sera parenté à lui. C'est comme un _null_ que Unreal reconnaitra comme effector.

Ouvrir le SKM, puis faire clic droit sur un bone -> AddSocket, puis le nommer.

<img width="404" height="515" alt="image" src="https://github.com/user-attachments/assets/a698e56d-271b-4c25-a895-b6ed68c61979" />

## AnimMontage

### Création

  1. Clic droit dans le Content Drawer -> AnimMontage.
  2. Choisissez le SKM sur lequel le créer.
  3. Vous aurez dans l'interface en bas à droite toutes les animations déja importées dans le projet pour votre SKM. Drag&Drop une dans le montage pour la voir.
<img width="1020" height="283" alt="image" src="https://github.com/user-attachments/assets/00e7d5a8-ed44-4285-a2f8-b23eb921cb0a" />

  4. Déroulez la ligne `Notifies`,

<img width="201" height="58" alt="image" src="https://github.com/user-attachments/assets/804a2089-8b71-40a3-8988-376ec2399e0c" />

vous pouvez maintenant faire clic droit sur cette ligne dans la timeline, puis ajouter des éléments, un VFX Niagara par exemple.

<img width="573" height="427" alt="image" src="https://github.com/user-attachments/assets/ed55c85e-8ee4-4aa5-b8ad-a2f4994cd3dd" />

  > Vous pouvez ajouter autant de lignes et d'events Notifies que nécessaires

  5. Cliquez sur le notify que vous venez de rajouter, et vous pouvez en modifier ses paramètres.

  > `SocketName` : Le nom du socket sur lequel faire spawn le Niagara

  > Pour les autres paramètres, passez simplement la souris sur le nom pour voir ce qu'il fait

<img width="315" height="482" alt="image" src="https://github.com/user-attachments/assets/a1724ef4-61ba-4972-bed0-41ed3542118a" />

## Sequencer

Vous pouvez maintenant ajouter votre AnimMontage dans votre LevelSequence et tout se jouera comme dans ce dernier.
