Become root

`$ doas su`

Download image from an ftp: Sample ftp server and image used below. 

`# ftp://openbsd.c3sl.ufpr.br/pub/OpenBSD/6.1/amd64/install61.fs`

Use signify along with the corresponding SHA256.sig file to cryptographically verify download image. Below command is a sample. Please change according to image you are downloading. 

`$ signify -Cp /etc/signify/openbsd-XX-base.pub -x SHA256.sig miniroot*.fs`

Signature Verified

minirootXX.fs: OK

Find out your USB device name.

`# sysctl hw.disknames`

`hw.disknames=sd0:347515598e1defcf,sd1:,sd2:29cca5216f57ff85`

To get more info about sd0 (my usb pen), type:

`# dmesg | grep sd0`



