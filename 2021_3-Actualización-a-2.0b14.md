* Vea una breve descripción de las novedades en <https://github.com/pasosdeJesus/sivel2/releases/tag/v2.0b14>
* Saque copia por lo menos de los archivos `config/database.yml` y `config/initializers/sip.rb` (aunque se sugiere también que saque copia de `config/application.rb` y `config/initializers/punto_montaje.rb`):
```
cp config/database.yml config/initializers/sip.rb tmp
```
* Si está actualizando de github renombre la rama `master` por la rama `main`:
```
git checkout master
git branch -m master main
git fetch origin
git branch -u origin/main main
git pull
```
* Copie el archivo `.env.plantilla` en `.env` y editelo para establecer las variables de configuración.  Los valores por poner puede obtenerlos de las copias que hizo.
```
cp .env.plantilla .env
${EDITOR} .env
```
* Ejecute migraciones y otros procedimiento de actualización (incluyendo reiniciar):
```
bin/migra
```