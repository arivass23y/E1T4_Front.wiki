- ## FTP instalatu
`sudo apt install vsftpd`

- ## Erabiltzaileek FTP erabiltzea debekatzen duen fitxategia editatzeko komandoa.
`sudo nano /etc/ftpusers`

- ## /etc/ftpusers fitxategiaren edukia
frontuser

- ## sshd_config konfiguratzeko komandoa
`sudo nano /etc/vsftpd.conf`

- ## sshd_config Konfigurazioa
### Autentifikazioa
Zuzentarau honek IPv6-n entzutea gaitzen du. <br>
`listen_ipv6=YES`

Konexio anonimoa ahalbidetzen du. <br>
`anonymous_enable=YES`

Tokiko erabiltzaileei saioa hasteko aukera ematen die. <br>
`local_enable=YES`

Erabiltzaileei fitxategietan/karpetetan aldaketak egiteko baimena ematen die. <br>
`write_enable=YES`

Erabiltzaile anonimoei fitxategiak igotzea debekatzen die, eduki gaiztoa izan baitezakete. <br>
`anon_upload_enable=YES` <br><br>
Ez dio erabiltzaile anonimoari direktorioak sortu edo aldatzeko aukerarik ematen. <br>
`anon_mkdir_write_enable=YES` <br>
`anon_other_write_enable=NO` <br>

Erabiltzaile anonimoa konektatuko den eta kaiolatuta egongo den karpeta. <br>
`anon_root=/srv/ftp/public`

Kargatze eta deskargen erregistroa gaitzen eta gordetzen du. <br>
`xferlog_enable=YES`

Segurtasun arazoak saihesteko, tokiko erabiltzaileak beren sukurtsaletan blokeatzea. <br>
`chroot_local_user=YES`

Direktiba honek chroot-aren barruan idaztea ahalbidetzen du. <br>
`allow_writeable_chroot=YES`

Zehaztu ziurtagiria eta gako pribatua SSL/TLS enkriptatzea FTPn erabiltzeko. <br>
`rsa_cert_file=/etc/ssl/private/ftp/vsftpd.pem` <br>
`rsa_private_key_file=/etc/ssl/private/ftp/vsftpd.pem`

Gaitu FTP segurua (FTPS). Honek pasahitzak eta datuak enkriptatuta transmititzen direla ziurtatzen du. <br>
`ssl_enable=YES`