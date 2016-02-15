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

Normalement pris en compte dans l'install de Sylvain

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


**BACKUP CLONE DISK**

***

**dd if=/dev/olddrive of=/dev/newdrive conv=noerror,sync**

_if you have some badsectors, you can use also **dd_rescue**_

_noerror makes it continue on errors, sync will cause regions that can not be read on olddrive (bad sectors) to be skipped on newdrive as well so the data stays in the same place._

_for speed, you'd usually also add a larger block size, such as bs=1M - however you risk skipping an entire 1MB chunk for a single failing 512byte block. so you should do that only if you have large contiguous regions that failed (I once lost 10% of a drive)._

_In terms of disk stress, it's the best option since dd reads the old dying disk from beginning till end, without using seeks which are stressful to the drive._

_If you're looking for a more aggressive approach, try ddrescue / dd_rescue, however I don't recommend them personally, as they try to re-read faulty regions, stressing the drive even more._

_Stay clear of rsync/cp/partimage on dying drives. Lots of seeks lots of stress, and they can't handle bad sectors. I do not know clonezilla so I can't speak for or against it, if it's more like rsync/cp/partimage than dd, then it would be a bad idea as well._
