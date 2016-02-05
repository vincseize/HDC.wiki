Welcome to the HDC wiki!

Note :un paquet supplémentaire à installer

emerge --ask sys-apps/ifplugd ( optional )

Requis : 2 commands, 2 fichiers, virer l ancien grabber dans init.d

***

**ROOT**

***

/root/grabber_start.sh
/root/disableLogs ( optional )

des logs sont crées ou non en fonction de la presence de /root/disableLogs

***

**ETC/INIT.D**

***

/etc/init.d/grabber-start

***

**RC UPDATE**

***

- rc-update add grabber-start default

***

**WIFI WEP WAP2 Manager**

***

_donc normalement pris en compte 

( https://wiki.gentoo.org/wiki/Network_management_using_DHCPCD )

dans doc doc_installHC.txt line 72_

/etc/fstab

/dev/sda1 / ext4 noatime,discard 0 1

/etc/conf.d/net

config_enp4s0=("dhcp")

config_wlp1s0=("dhcp")

modules="wpa_supplicant"

/etc/conf.d/keymaps

keymap="fr"

windowkeys="YES"

fix_euro="YES"


conf wifi :+1: 

wpa_lci


***


**BACKUP**

***

[vincseize.net/_FTP/HC_backup.tar.gz](http://vincseize.net/HC_backup.tar.gz)

Dossiers archivés 340 Mo :

bin boot etc home lib lib32 lib64 opt root sbin tmp var