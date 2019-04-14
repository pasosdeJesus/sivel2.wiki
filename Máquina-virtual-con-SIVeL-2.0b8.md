Está disponible en http://adj.pasosdejesus.org/pub/AprendiendoDeJesus/adJ64-rubymin.vdi

Se trata de un disco duro virtual de 2.3GB para VirtualBox (o qemu), puede crearse una máquina virtual con una de estas herramientas con al menos 1G en RAM y 1 procesador.

* Sistema operativo: adJ/OpenBSD 6.4 ver operacíon básica en http://pasosdejesus.github.io/basico_adJ/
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

* Lenguaje: ruby 2.6.1 ver como se configuró en <http://pasosdejesus.github.io/usuario_adJ/conf-programas.html#ruby>

* Marco de desarrollo: Rails 5.2.3   Ver su documentación en https://guides.rubyonrails.org/

* SIVeL2: Rama master de lo que será 2.0b9 clonada de <https://github.com/pasosdeJesus/sivel2.git> 
  * Ubicada en `/var/www/htdocs/sivel2`
  * Configurada para usar e instalar gemas en /var/www/bundler/ruby/2.6

Para que pueda ver en el navegador de su equipo anfitrión la aplicación corriendo se recomienda:
* Configurar la tarjeta de red de VirtualBox en modo `Adaptador puente` para que el sistema tome la configuración de su red interna (toma cambios de red  con `doas sh /etc/netstart`).  
* Ver la IP de su red interna que le fue asignada con `ifconfig`
* Si inica el servidor de desarrollo de SIVeL 2 con:
  ```
  cd /var/www/htdocs/sivel2
  bin/rails s -p 3000 -b 0.0.0.0
  ```
* Vea la aplicación corriendo  en el navegador de la máquina anfitrion remplazando por la IP en la red interna con un URL de la forma <http://192.168.0.105:3000/sivel2/>

Para desarrollar se recomienda emplear `ssh` para conectarse a la máquina virtual y poder copiar y pegar con facilidad así como transmitir información por `scp`.

----
