Become root

`$ doas su`

Download image from an ftp: Sample ftp server and image used below. 

`# ftp://openbsd.c3sl.ufpr.br/pub/OpenBSD/6.1/amd64/install61.fs`

Use signify along with the corresponding SHA256.sig file to cryptographically verify download image.

`$ signify -Cp /etc/signify/openbsd-XX-base.pub -x SHA256.sig miniroot*.fs`

Signature Verified

minirootXX.fs: OK



