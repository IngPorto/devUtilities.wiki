### Crear Fork para comenzar el desarrollo

1. Crear el fork del repositorio
2. Clonar el fork del repositorio git clone --http_url_repositorio_fork--
3. Adicionar referencia al repositorio maestro git remote add upstream url_repositorio_master

### Desarrollo de nueva funcionalidad o Ajuste

1. Crear rama para trabajar git checkout -b --nombre_rama--
2. Verificar cambios realizados por archivos git status
3. Verificar cambios detallados git diff
4. Adicionar cambios para enviar git add --nombre_archivo--
5. Crear el commit para los cambios a enviar git commit
6. Enviar los cambios al repositorio git push -u origin --nombre_rama--

### Actualizar cambios desde master

1. Descargar cambios del repositorio maestro git fetch upstream
2. Cambiar a la rama maestra git checkout master
3. Actualizar el repositorio con los cambios del repositorio maestro git pull upstream master

### Mezclar cambios en rama de calidad Desde el clon del repositorio maestro

1. Cambiar a la rama de calidad git checkout calidad
2. Mezclar los cambios de desarrollo git merge desarrollo
3. Actualizar los cambios en el servidor git push -u origin calidad

### Mezclar cambios en rama maestra Desde el clon del repositorio maestro

1. Cambiar a la rama de maestra git checkout master
2. Mezclar los cambios de calidad git merge calidad
3. Actualizar los cambios en el servidor git push -u origin master