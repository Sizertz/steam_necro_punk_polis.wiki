# Git and Github
Git est un logiciel de gestion de versions décentralisé.

## Mise en place
1. Créer un compte sur Github
2. Installer Github desktop : https://desktop.github.com/ (includes git LFS)
3. Cloner le repo
4. 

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