## SSH instalazioa

sudo apt install openssh-server

## sshd_config konfiguratzeko komandoa
`sudo nano /etc/ssh/sshd_config`

## sshd_config Konfigurazioa
### Autentificación
Ukatu SSH konexioa frontuser erabiltzaileari.<br>
**`DenyUsers frontuser`**

Debekatu root saioa hastea.<br>
**`PermitRootLogin no`**

Gehienez 2 saio aldi berean. <br>
**`MaxSessions 2`**

Gakoen bidezko autentifikazioa baimendu. <br>
**`PubkeyAuthentication yes`**

SSH gakoaren ruta. <br>
**`AuthorizedKeysFile ./ssh/autorized_keys .ssh/authorized_keys2`**

Debekatu pasahitzaren bidezko autentifikazioa. <br>
**`PasswordAuthentication no`**

Deskonektatu SSH 5 minutu inaktibo egon ondoren. <br>
**`ClientAliveInterval 300`**

5 minutuz jarduerarik ez badago, konexioa moztu egiten da, aukera bakarra duelako. <br>
**`ClientAliveCountMax 1`**