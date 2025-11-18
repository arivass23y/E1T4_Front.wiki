## HTTP instalatu
`sudo apt install apache2`

## Comando para editar el fichero que prohibe el uso FTP a los usuarios.
`sudo nano /etc/ftpusers`

## apache konfiguratzeko komandoa
`sudo nano /etc/apache2/apache2.conf`

## frontend.conf Konfigurazioa (Web orri publikoa)
Aquellas conexiones que se conecten desde HTTP seran redirigidos a la version HTTPS. <br>
`<VirtualHost *:80>` <br>
        ServerName www.talde4.edu <br>
        Redirect permanent / https://www.talde4.edu/ <br>
</VirtualHost> <br>
<VirtualHost *:443> <br>
        ServerName www.talde4.edu <br>
        DocumentRoot /var/www/E1T4_Front <br>

        SSLEngine on <br>
        SSLCertificateFile /etc/ssl/private/talde4/talde4.crt <br>
        SSLCertificateKeyFile /etc/ssl/private/talde4/talde4.key <br>

        ErrorLog ${APACHE_LOG_DIR}/talde4-error.log <br>
        CustomLog ${APACHE_LOG_DIR}/talde4-access.log combined <br>


        <Directory /var/www/E1T4_Front> <br>
                Options Indexes FollowSymLinks <br>
                AllowOverride all <br>
                Require all granted <br>
        </Directory> <br><br>

        DirectoryIndex index.html index.php<br>
</VirtualHost>