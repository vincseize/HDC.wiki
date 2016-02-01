Welcome to the HDC wiki!

Note : aucun paquet supplémentaire n'est à installer

Requis : 2 commands, 4 fichiers

**ROOT**

***

/root/grabber_start.sh
/root/wificheck.sh
/root/disableLogs ( optional )

des logs sont crées ou non en fonction de la presence de /root/disableLogs

**ETC/INIT.D**

***

/etc/init.d/grabber-start
/etc/init.d/wificheck

** RC UPDATE **

***

- rc-update add wificheck default
- rc-update add grabber-start default
