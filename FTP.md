- **FTP instalatu**  
  `sudo apt install vsftpd`

- **Erabiltzaileek FTP erabiltzea debekatzen duen fitxategia editatzeko komandoa**  
  `sudo nano /etc/ftpusers`

- **/etc/ftpusers fitxategiaren edukia**  
  frontuser

- **sshd_config konfiguratzeko komandoa**  
  `sudo nano /etc/vsftpd.conf`

- **sshd_config Konfigurazioa**
    - **Autentifikazioa**  
      Zuzentarau honek IPv6-n entzutea gaitzen du.  
      `listen_ipv6=YES`

      Konexio anonimoa ahalbidetzen du.  
      `anonymous_enable=YES`

      Tokiko erabiltzaileei saioa hasteko aukera ematen die.  
      `local_enable=YES`

      Erabiltzaileei fitxategietan/karpetetan aldaketak egiteko baimena ematen die.  
      `write_enable=YES`

      Erabiltzaile anonimoei fitxategiak igotzea debekatzen die, eduki gaiztoa izan baitezakete.  
      `anon_upload_enable=YES`

      Ez dio erabiltzaile anonimoari direktorioak sortu edo aldatzeko aukerarik ematen.  
      `anon_mkdir_write_enable=YES`  
      `anon_other_write_enable=NO`

      Erabiltzaile anonimoa konektatuko den eta kaiolatuta egongo den karpeta:  
      `anon_root=/srv/ftp/public`

      Kargatze eta deskargen erregistroa gaitzen eta gordetzen du.  
      `xferlog_enable=YES`

      Segurtasun arazoak saihesteko, tokiko erabiltzaileak beren sukurtsaletan blokeatzea.  
      `chroot_local_user=YES`

      Direktiba honek chroot-aren barruan idaztea ahalbidetzen du.  
      `allow_writeable_chroot=YES`

      Zehaztu ziurtagiria eta gako pribatua SSL/TLS enkriptatzea FTPn erabiltzeko.  
      `rsa_cert_file=/etc/ssl/private/ftp/vsftpd.pem`  
      `rsa_private_key_file=/etc/ssl/private/ftp/vsftpd.pem`

      Gaitu FTP segurua (FTPS). Honek pasahitzak eta datuak enkriptatuta transmititzen direla ziurtatzen du.  
      `ssl_enable=YES`
