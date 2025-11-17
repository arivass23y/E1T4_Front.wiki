## FTP instalatu

**`sudo apt install vsftpd`**

## Comando para editar el fichero que prohibe el uso FTP a los usuarios.
`sudo nano /etc/ftpusers`

## Contenido del fichero /etc/ftpusers
frontuser

## sshd_config konfiguratzeko komandoa
`sudo nano /etc/vsftpd.conf`

## sshd_config Konfigurazioa
### Autentificación
Denegar la conexion SSH al usuario frontuser.<br>
**`listen_ipv6=YES`**

Prohibir el inicio de sesion al root<br>
**`anonymous_enable=YES`**

Un maximo de 2 sesiones al mismo tiempo. <br>
**`local_enable=YES`**

Permitir autentificacion por claves. <br>
**`write_enable=YES`**

Ruta de la clave del SSH. <br>
**`anon_upload_enable=NO`**

Prohibir la autentificacion por contraseña. <br>
**`anon_mkdir_write_enable=NO`** <br>
**`anon_other_write_enable=NO`**

Cortar conexion ssh tras 5 minutos de inactividad. <br>
**`anon_root=/srv/ftp/public`**

Si a los 5 minutos hay inactividad, la conexion se corta porque solo tiene una oportunidad. <br>
**`xferlog_enable=YES`**