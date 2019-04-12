* Sistema operativo: adJ/OpenBSD 6.4
  * Sólo tiene la cuenta de usuario `servidor` con clave `servidor`, la cual pertenece al grupo `wheel` (administradores) y está configurada para dar ordenes como administrador usando `doas`

* Configuración de red: 
  * `dhcp` configurado en `/etc/hostname.em0`

* Escritorio gráfico:
  * `fluxbox`

* Terminal
  * `xterm` que recomendamos usar con `tmux`

* Base de datos: PostgreSQL 11.2
  * Tiene datos en `/var/postgresql/data` y conexión (socket) en `/var/www/var/run/postgresql`
  * El usuario PostgreSQL administrador es `postgres`, la clave del mismo está en el archivo `/var/postgresql/.pgpass` y para evitar que la pregunte en operaciones administrativas se recomienda hacerlas desde la cuenta de sistema operativo `_postgresql`. Por ejemplo para crear un usuario PostgreSQL:
```
doas su - _postgresql
createuser -h /var/www/var/run/postgresql -U postgres  -s nuevousuario
```
  * Se ha creado el superusuario PostgreSQL `sipdes` con clave `sipdes`
  * Se ha creado la base de datos `sivel2gen_des` donde opera versión de desarrollo de SIVeL2

* Lenguaje: ruby 2.6.1

* Marco: Rails 5.2.3 

* SIVeL2: Rama master de lo que será 2.0b9
 * Ubicada en /var/www/htdocs/sivel2 
 * Configurada para usar e instalar gemas en /var/www/bundler/ruby/2.6

Para que pueda ver en el navegador de su equipo anfitrion la aplicación corriendo se recomienda:
- Configurar la tarjeta de red de VirtualBox en modo Adaptador puente