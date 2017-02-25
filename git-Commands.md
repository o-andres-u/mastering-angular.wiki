Here are some useful commands to practice with Git.


***
// Para iniciar un repositorio dada una URL de un repositorio central
### git clone URL

***
// Para agregar un archivo del workspace al stage
### git add

***
// Para agregar todos los archivos modificados al stage
### git add .

***
// Para saber el estado actual de los archivos y su sincronización con el repositorio
### git status

***
// Para pasar los archivos del stage al repositorio local
### git commit

***
// Para pasar los archivos del repositorio local al repositorio central
### git push origin

***
// Para actualizar el repositorio local y el workspace desde el repositorio central
### git pull

***
// Para crear un nuevo branch y hacer switch a este
### git checkout -b NOMBRE_NUEVO_BRANCH

***
// Para hacer switch a este
### git checkout NOMBRE_BRANCH

***
// Para ver el log de los commits como una gráfica
### git log --graph

***
// Para guardar temporalmente los archivos modificados en una caché
### git stash

***
// Para aplicar los cambios que hay en la caché a una rama específica
git stash apply
