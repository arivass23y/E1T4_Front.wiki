## FTP instalatu

**`sudo apt install vsftpd`**

## Comando para editar el fichero que prohibe el uso FTP a los usuarios.
`sudo nano /etc/ftpusers`

## Contenido del fichero _/etc/ftpusers_

## _sshd_config_ konfiguratzeko komandoa
`sudo nano /etc/vsftpd.conf`

## `sshd_config` Konfigurazioa
### Autentificación
Denegar la conexion SSH al usuario frontuser.<br>
**`DenyUsers frontuser`**

Prohibir el inicio de sesion al root<br>
**`PermitRootLogin no`**

Un maximo de 2 sesiones al mismo tiempo. <br>
**`MaxSessions 2`**

Permitir autentificacion por claves. <br>
**`PubkeyAuthentication yes`**

Ruta de la clave del SSH. <br>
**`AuthorizedKeysFile ./ssh/autorized_keys .ssh/authorized_keys2`**

Prohibir la autentificacion por contraseña. <br>
**`PasswordAuthentication no`**

Cortar conexion ssh tras 5 minutos de inactividad. <br>
**`ClientAliveInterval 300`**

Si a los 5 minutos hay inactividad, la conexion se corta porque solo tiene una oportunidad. <br>
**`ClientAliveCountMax 1`**