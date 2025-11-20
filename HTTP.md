## HTTP instalatu
`sudo apt install apache2`

## Erabiltzaileek FTP erabiltzea debekatzen duen fitxategia editatzeko komandoa.
`sudo nano /etc/ftpusers`

## Fontend

### apache web orria publikoa konfiguratzeko komandoa
`sudo nano /etc/apache2/frontend.conf`

### frontend.conf konfigurazioa (Web orri publikoa)
```
# HTTP bidez egindako konexioak HTTPS bertsiora birbideratuko dira.
<VirtualHost *:80> 
        ServerName www.talde4.edu 
        Redirect permanent / https://www.talde4.edu/ 
</VirtualHost>
# 80 portuan dauden konexioak HTTPSra birbideratuko dira.
<VirtualHost *:443>
        # Web orrian sartzeko alias/dominioa
        ServerName www.talde4.edu
        # Web orrian dagoen direktorioa
        DocumentRoot /var/www/E1T4_Front

        # Gaitu SSL/TLS enkriptatzea gune honetarako.
        SSLEngine on
        # Ziurtagiri publikoaren bidea.
        SSLCertificateFile /etc/ssl/private/talde4/talde4.crt
        # Ziurtagiriarekin lotutako gako pribatuaren bidea.
        SSLCertificateKeyFile /etc/ssl/private/talde4/talde4.key

        # Guneko erroreak gordeko diren fitxategia.
        ErrorLog ${APACHE_LOG_DIR}/talde4-error.log
        # Sarbide-eskaerak erregistratzen diren fitxategia.
        CustomLog ${APACHE_LOG_DIR}/talde4-access.log combined

        # Webguneko karpetan aplikatutako arauak.
        <Directory /var/www/E1T4_Front>
                # Indizea: fitxategien zerrenda erakusten du index.html fitxategirik ez badago.
                # FollowSymLinks: direktorio barruko esteka sinbolikoak jarraitzeko aukera ematen dizu.
                Options Indexes FollowSymLinks

                # Proiektuaren barruan .htaccess erabiltzea baimentzen du.
                AllowOverride all
                # Edozein bezerori direktorio honetara sartzeko aukera ematen dio.
                Require all granted
        </Directory>

        Alias /E1T4_Back /var/www/E1T4_Back
        <Directory /var/www/E1T4_Back>
                Options Indexes FollowSymLinks
                AllowOverride All
                Require all granted
        </Directory>

        # Lehenengoz bilatuko dituzten fitxategiak.
        DirectoryIndex index.html index.php
</VirtualHost>
```
## Backend
### backend.conf konfigurazioa (Sare pribatua)
```
<VirtualHost *:80>
        ServerName www.zerbitzari4.edu
        Redirect permanent / https://www.zerbitzari.edu/
</VirtualHost>
<VirtualHost *:443>
        # Web orrian sartzeko alias/dominioa
        ServerName www.zerbitzari4.edu
        # Web orrian dagoen direktorioa
        DocumentRoot /var/www/E1T4_Back

        # Gaitu SSL/TLS enkriptatzea gune honetarako.
        SSLEngine on
        # Ziurtagiri publikoaren bidea.
        SSLCertificateFile /etc/ssl/private/talde4/talde4.crt
        # Ziurtagiriarekin lotutako gako pribatuaren bidea.
        SSLCertificateKeyFile /etc/ssl/private/talde4/talde4.key

        # Guneko erroreak gordeko diren fitxategia.
        ErrorLog ${APACHE_LOG_DIR}/talde4-error.log
        # Sarbide-eskaerak erregistratzen diren fitxategia.
        CustomLog ${APACHE_LOG_DIR}/talde4-access.log combined


        <Directory /var/www/E1T4_Back>
                # Indizea: fitxategien zerrenda erakusten du index.html fitxategirik ez badago.
                # FollowSymLinks: direktorio barruko esteka sinbolikoak jarraitzeko aukera ematen dizu.
                Options Indexes FollowSymLinks

                # Proiektuaren barruan .htaccess erabiltzea ez du baimentzen du.
                AllowOverride none
                # Beharrezkoa den IPa sartzeko ahal izateko
                Require ip 192.168.202.136
        </Directory>
</VirtualHost>```