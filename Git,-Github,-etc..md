# Git and Github
Git est un logiciel de gestion de versions décentralisé.
Github est une platforme web qui héberge des projets git.
Git c'est très puissant, mais dans notre cas on va essentiellement s'en servir comme d'un cloud évolué, où les synchronisations doivent être faites à la main et en plusieurs étapes.

## Mise en place
1. Créer un compte sur Github
2. Installer Github desktop : https://desktop.github.com/ (includes git LFS)
3. Cloner le repo
    * ![image](https://user-images.githubusercontent.com/44469800/160654953-a2d31258-8d4c-4089-bf21-b6bb60947bc9.png)


## Workflow avec Github desktop
0. Je travaille normalement sur mon projet. Je sauvegarde régulièrement. J'ajoute et je supprime des fichiers... 

1. **stage**
   * je sélectionne les fichiers dont je veux valider les modifications/création/suppression
       * on ne commit pas les modifications dont on sait que les autres n'en voudront pas
       * on évite de commit des fichiers qu'on ne reconnait pas
       * mais dans le doute il vaut mieux trop commit que pas assez, parce que tant que le commit existe, rien de son contenu n'est perdu

1. **commit**
   * j'écris un commentaire décrivant le contenu des modifications
       * je peux aussi ajouter des détails dans le champ description mais c'est rarement nécessaire
   * j'appuie sur le bouton
   * le commit crée un noeud dans l'arbre de l'historique du projet, qui est stocké sur notre machine locale.

2. **fetch**
   * le fetch consiste simplement à demander au repo distant (Github) s'il y a eu des nouvelles modifs envoyées par quelqu'un d'autre depuis la dernière fois

3. **pull** (et merge)
   * le pull récupère les modifs présentes sur le repo distant qui ne sont pas présentes sur notre repo local.
   * il tente de fusionner (merge) les deux arbres d'historique en insérant les commits distants avant nos nouveaux commits
   * si les commits locaux et distants ne touchent pas aux mêmes fichiers (ou pas aux mêmes lignes dans le cas d'un fichier texte), alors c'est automatique
   * sinon il faut résoudre les conflits manuellement (choisir une des deux versions pour un fichier binaire, ou merge les modifs dans un fichier texte)

4. **push**
   * le push tente de coller tous nos nouveaux commits au bout de l'historique présent sur le repo distant
   * le push échoue si le "point de départ" de notre historique n'est pas identique à celui du repo distant. Typiquement, si qqn d'autre a push depuis notre dernier pull

### Quand faire un commit?
je peux vouloir faire un commit dans plusieurs cas de figure : 
* j'ai atteint une étape importante
* un de mes fichiers a atteint une version à laquelle je peux vouloir revenir plus tard
* je veux envoyer mes modifs au reste du groupe
* **je veux récupérer les modifs des autres**

### Remarque
> Ce qui est bien avec git c'est que tant que le commit existe rien de son contenu n'est perdu.
> 
> Faire des commit de tout et n'importe quoi c'est pas une bonne pratique parce que ça salit le repo et l'historique.
> 
> MAIS dans le doute, avant de faire une opération git quelconque, il vaut toujours mieux commit ses modifs.


### Quelques exceptions à l'ordre ci-dessus
* Le fetch peut être exécuté n'importe quand. C'est un opération qui ne modifie rien donc c'est "sans danger".
* Il n'est pas nécessaire de push après chaque commit. On peut pusher plusieurs commits.
* Inversement, il n'est pas nécessaire d'avoir des commits non pushés pour faire un pull
* MAIS évitez de pull si vous avez des modifs non-commitées. Le bon réflexe à prendre c'est de commit avant de pull.
* Techniquement on peut essayer de push avant de pull, mais c'est une mauvaise pratique. Le bon réflexe à prendre c'est de toujours fetch et pull avant de push.

# Git LFS
### verifier install
```git
git lfs install
```
### convert new PSD files into LFS
```git
git lfs track "*.psd"
```
### convert an old file into LFS
after previous step :
```git
git rm --cached "oldFile.psd"
```
then simply commit the file (given you've already LFS-tracked .psd files)

### Untrack files
```git
git lfs untrack "*.psd"
git rm --cached "*.psd"
```
then you can re-commit them to standard git normally if required