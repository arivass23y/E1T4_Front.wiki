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
Esta directiva habilita la escucha en IPv6. <br>
**`listen_ipv6=YES`**

Permite la conexion anonima. <br>
**`anonymous_enable=YES`**

Permite el inicio de sesion de los usuarios locales. <br>
**`local_enable=YES`**

Permite que los usuarios locales produzcan cambios en los ficheros/carpetas. <br>
**`write_enable=YES`**

Prohibe que un usuario anonimo suba archivos pues podrian tener contenido malicioso. <br>
**`anon_upload_enable=NO`**

No permite que el anonimo cree o modifique directorios. <br>
**`anon_mkdir_write_enable=NO`** <br>
**`anon_other_write_enable=NO`** <br>

Carpeta donde el usuario anonimo se conectara y estara encarcelado. <br>
**`anon_root=/srv/ftp/public`**

Habilita y guarda el log del las subidas y descargas. <br>
**`xferlog_enable=YES`**

Encarcelar los usuarios locales en sus ramas para evitar problemas de seguridad. <br>
**`chroot_local_user=YES`**

Esta directiva permite escribir dentro del chroot. <br>
**`allow_writeable_chroot=YES`**

Especifica el certificado y la clave privada para usar cifrado SSL/TLS en FTP. <br>
**`rsa_cert_file=/etc/ssl/private/ftp/vsftpd.pem`** <br>
**`rsa_private_key_file=/etc/ssl/private/ftp/vsftpd.pem`**

Activa FTP seguro (FTPS). Con esto las contraseñas y datos viajan cifrados. <br>
**`ssl_enable=YES`**