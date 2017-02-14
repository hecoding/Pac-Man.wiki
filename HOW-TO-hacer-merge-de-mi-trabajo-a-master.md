> **precondición**: estar en tu rama, tener los commits hechos

La variable `turama` es el nombre de tu rama.  

Actualizar tu rama a github (el repo remoto) para que nos enteremos de los cambios
```bash
git push
```
Actualizamos master con lo nuevo de remoto
```bash
git checkout master
git pull
git checkout turama
```
Hacemos merge para añadir lo nuevo a tu rama
```bash
git merge master
# arreglar conflictos si los hubiera
```
Actualizamos master con tus commits
```bash
git checkout master
git pull
git merge turama
```
Subimos al remoto y terminamos
```bash
git push
git checkout turama
```
> **postcondición**: 😎
