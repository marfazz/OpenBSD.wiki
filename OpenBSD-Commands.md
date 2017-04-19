Become root

`$ doas su`

Download image from an ftp: Sample ftp server and image used below. 

`# ftp://openbsd.c3sl.ufpr.br/pub/OpenBSD/6.1/amd64/install61.fs`

Use signify along with the corresponding SHA256.sig file to cryptographically verify download image. Below command is a sample. Please change according to image you are downloading. 

`$ signify -Cp /etc/signify/openbsd-XX-base.pub -x SHA256.sig miniroot*.fs`

Sample outoputs:

`Signature Verified`

`minirootXX.fs: OK`

Find out your USB device name.

`# sysctl hw.disknames`

`hw.disknames=sd0:347515598e1defcf,sd1:,sd2:29cca5216f57ff85`

To get more info about sd2 (my usb pen), type:

`# dmesg | grep sd2`

sample outputs:

`sd2 at scsibus5 targ 1 lun 0: <Verbatim, STORE N GO, 5.00> SCSI4 0/direct removable serial.18a503026B20EC3A9957
sd2: 14772MB, 512 bytes/sector, 30253056 sectors
sd2 detached
sd2 at scsibus5 targ 1 lun 0: <Verbatim, STORE N GO, 5.00> SCSI4 0/direct removable serial.18a503026B20EC3A9957
sd2: 14772MB, 512 bytes/sector, 30253056 sectors`

The following command shows more information about sd2:

`# disklabel sd2`

sample outputs:

`# /dev/rsd0c:
type: SCSI
disk: SCSI disk
label: BIWIN SSD       
duid: 347515598e1defcf
flags:
bytes/sector: 512
sectors/track: 63
tracks/cylinder: 255
sectors/cylinder: 16065
cylinders: 3828
total sectors: 61500000
boundstart: 64
boundend: 61496820
drivedata: 0`

`16 partitions:
#                size           offset  fstype [fsize bsize  cpg]
  a:          4208960               64  4.2BSD   2048 16384    1 # /
  b:          1044231          4209024    swap                   # none
  c:         61500000                0  unused                   
  d:          8401952          5253280  4.2BSD   2048 16384    1 # /home
  e:          2088448         13655232  4.2BSD   2048 16384    1 # /tmp
  f:          6281408         15743680  4.2BSD   2048 16384    1 # /usr
  g:          8385952         22025088  4.2BSD   2048 16384    1 # /usr/local
  h:          2088448         30411040  4.2BSD   2048 16384    1 # /usr/X11R6
  i:          4192960         32499488  4.2BSD   2048 16384    1 # /var
  j:          4192960         36692448  4.2BSD   2048 16384    1 # /var/log`


