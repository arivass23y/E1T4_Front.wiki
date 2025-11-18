## HTTP instalatu
`sudo apt install apache2`

## Comando para editar el fichero que prohibe el uso FTP a los usuarios.
`sudo nano /etc/ftpusers`

## apache konfiguratzeko komandoa
`sudo nano /etc/apache2/apache2.conf`

## frontend.conf Konfigurazioa (Web orri publikoa)
```
# Aquellas conexiones que se conecten desde HTTP seran redirigidos a la version HTTPS.
<VirtualHost *:80> 
        ServerName www.talde4.edu 
        Redirect permanent / https://www.talde4.edu/ 
</VirtualHost>
# Las conexiones del puerto 80 seran redirigidos al HTTPS
<VirtualHost *:443>
        # Web orrian sartzeko alias/dominioa
        ServerName www.talde4.edu
        # Web orrian dagoen direktorioa
        DocumentRoot /var/www/E1T4_Front

        # Activa el cifrado SSL/TLS para este sitio
        SSLEngine on
        # Ruta del certificado público
        SSLCertificateFile /etc/ssl/private/talde4/talde4.crt
        # Ruta de la clave privada asociada al certificado
        SSLCertificateKeyFile /etc/ssl/private/talde4/talde4.key

        # Archivo donde se guardarán errores del sitio
        ErrorLog ${APACHE_LOG_DIR}/talde4-error.log
        # Archivo donde se registran las peticiones de acceso
        CustomLog ${APACHE_LOG_DIR}/talde4-access.log combined

        # Reglas aplicadas a la carpeta del sitio web 
        <Directory /var/www/E1T4_Front>
                # Indexes → muestra el listado de archivos si no hay index.html
                # FollowSymLinks → permite seguir enlaces simbólicos dentro del directorio
                Options Indexes FollowSymLinks

                # Permite usar .htaccess dentro del proyecto
                AllowOverride all
                # Permite que cualquier cliente pueda acceder a este directorio
                Require all granted
        </Directory>

        # Lehenengoz bilatuko dituen fitxategiak
        DirectoryIndex index.html index.php
</VirtualHost>