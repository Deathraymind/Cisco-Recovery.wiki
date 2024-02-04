To recover a cisco device you need too boot into something called rommon which is the rommonitor, this is bellow the actual IOS so if you downloaded a crappy ios image you can boot into this mode by spamming controle-break, be sure that the image does not start decompressing or else you have to restart as the commands bellow will not allow you to download a new image. Now after you get into the terminal run these commands.


IP_ADDRESS=172.16.200.200
IP_SUBNET_MASK=255.255.0.0
DEFAULT_GATEWAY=172.16.1.1
TFTP_SERVER=172.16.1.13

TFTP_FILE=c2600-c-mz.123-1.bin
BOOT=flash:c2600-c-mz.123-1.bin







