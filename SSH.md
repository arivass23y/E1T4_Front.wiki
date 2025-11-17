## Instalacion de SSH

sudo apt install openssh-server

## sshd_config konfiguratzeko komandoa
`sudo nano /etc/ssh/sshd_config`

## sshd_config Konfigurazioa
### Autentificación
Denegar la conexion SSH al usuario frontuser.<br>
**`DenyUsers frontuser`**

Prohibir el inicio de sesion al root
**`PermitRootLogin no`**

Un maximo de 2 sesiones al mismo tiempo
**`MaxSessions 2`**

Permitir autentificacion por claves
**`PubkeyAuthentication yes`**

Ruta de la clave del SSH
**`AuthorizedKeysFile ./ssh/autorized_keys .ssh/authorized_keys2`**

Prohibir la autentificacion por contraseña
**`PasswordAuthentication no`**

Cortar conexion ssh tras 5 minutos de inactividad
**`ClientAliveInterval 300`**

Si a los 5 minutos hay inactividad, la conexion se corta porque solo tiene una oportunidad
**`ClientAliveCountMax 1`**