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

Creating install media

Flash drives

A bootable USB flash drive can be created by attaching the target device and copying over the image with dd(1).
Using OpenBSD, assuming the device was recognized as sd6:

`# dd if=install*.fs of=/dev/rsd6c bs=1m`

Note that the raw I/O device is used, rsd6c rather than sd6c.
Details of this will vary on other platforms. The GNU version of dd will require bs=1M (note the capital M) instead. If you're using a different OS, be sure to select the appropriate device name: /dev/sdX on Linux or /dev/rdiskX on macOS for example.



