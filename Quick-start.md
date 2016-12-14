## Overview
DAFT (Distributed Automatic Flasher Tester) is a tool for automated flashing and testing of an OS image on a real device. Its goal is to both standardize and simplify the testing on a variety of devices, while keeping minimal the cost and the complexity of the setup. In particular, it strives to use only inexpensive off-the shelf hardware components and to keep one single configuration that can be used by both large testing farms and individual testers/developers.

## How it works
At the highest level DAFT is called from the command line with device type and image file to be tested as its arguments:
```
daft joule os-image.img
```
DAFT will then procede to flash the image to the device. After that has been done successfully the new image is booted and tests are executed. Tests aren't strictly part of DAFT but rather DAFT includes tools and libraries to interact with the device so own tests can be written. 
## Creating DAFT setup
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/complete_setup.jpg?raw=true)
_Completed DAFT hardware setup._


Fewest mandatory steps to create Distributed Automatic Flasher Tester (DAFT) setup with one device under test (DUT) and a BeagleBone Black (BBB):

* [Get required hardware](#required-hardware)
* [Set up BeagleBone Black filesystem on the PC](#setting-up-beaglebone-black-filesystem-on-the-pc)
* [Configure secondary ethernet interface, NFS server, TFTP server and dnsmasq on the PC](#configuring-ubuntu-pc)
* [Set up the hardware](#setting-up-hardware)
* [Use DAFT](#using-daft)

## Required hardware
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/complete_setup_numbered.jpg?raw=true)
_1.USB to USB-mini cable 2.BeagleBone Black 3.Micro SD card 4.USB-Serial cable 5.Ethernet cable 6.BBB power supply 7.DUT power supply 8.Power jack extension cable 9.Relay 10.Dupont cables 11.DUT (Minnowboard MAX) 12.Micro SD card_

List of hardware needed for DAFT setup:

* PC preferably with Ubuntu (other distros should work also but guide is written for Ubuntu)
* Secondary ethernet interface for PC (easiest option is USB ethernet adapter, cheapest is PCI network card)
* BeagleBone Black
* Micro SD card for BBB uboot (optional)
* Ethernet cable
* USB to USB-mini cable (should come with BBB)
* [USB-serial cable](#usb-serial) (recommended for debugging BBB/DUT or for recording serial data from DUT)
* Device to test with: Joule or Minnowboard MAX/Turbot
* If DUT is Minnowboard (it has no internal storage), micro SD card or USB stick is required so testable image can be flashed to it
* Power supplies for BBB and DUT
* [GPIO controllable relay](#relays) and 3 dupont cables to connect it to BBB
* Barrel jack extension cable (so you don't have to cut power supply cable)

At the time of writing only Joule and Minnowboard MAX/Turbot are supported as DUT but any PC like device with BIOS should work with small tweaks. Older version of the setup was also tested to work with Intel Edison, BeagleBone Black and Intel Galileo V2 but they require some work on the Beaglebone filesystem to make them work.

## Setting up BeagleBone Black filesystem on the PC
TODO: Make scrpit/guide on how to make one from scratch

Download ready made BBB filesystem and extract it to root:
```
cd /
sudo wget address-to-bbb-fs
sudo tar -xzf bbb_nfs.tar.gz
```

## Configuring Ubuntu PC
There are few different ways to do everything but the end goal is to have static ip address on the secondary network interface (_192.168.30.1_) and to have DHCP, TFTP and NFS server running on that network. On different distro you might have to do things differently.

### Secondary network interface
Configure the secondary network interface to have static ip _192.168.30.1_. Use `ifconfig` to determine which one is the secondary network interface. Remove all the settings in `/etc/network/interfaces` for this interface and add following lines to it (change **eth1** to previously determined one):
```Bash
sudo vim /etc/network/interfaces
```
<pre>
auto <b>eth1</b>
iface <b>eth1</b> inet static
   address 192.168.30.1
   netmask 255.255.255.0
   network 192.168.0.0
</pre>
Restart the network interface (change **eth1** to previously determined one):
<pre>
sudo ifdown <b>eth1</b> && sudo ifup <b>eth1</b>
</pre>

### Dnsmasq
First install dnsmasq:
```
sudo apt install dnsmasq
```

Configure dnsmasq by adding `interface=eth1` and `dhcp-range=192.168.30.2,192.168.30.254,10m `lines to `/etc/dnsmasq.conf` (again instead of <b>eth1</b> use your secondary network interface name):
<pre>
sudo sh -c 'echo "interface=<b>eth1</b>" >> /etc/dnsmasq.conf'
sudo sh -c 'echo "dhcp-range=192.168.30.2,192.168.30.254,10m" >> /etc/dnsmasq.conf'
</pre>
Restart and enable dnsmasq so it automatically starts after reboot:
```
sudo systemctl restart dnsmasq
sudo systemctl enable dnsmasq
```

### TFTP server
First install required packages:
```
sudo apt install xinetd tftpd tftp
```
Create a new file `/etc/xinetd.d/tftp` and add these lines to it:
```
sudo vim /etc/xinetd.d/tftp
```
```
service tftp
{
	socket_type     = dgram
	protocol        = udp
	wait            = yes
	flags           = IPv4
	user            = root
	server          = /usr/sbin/in.tftpd
	server_args     = -u tftp -s /daft/
	disable         = no
}

```
Restart and enable xinetd service:
```
sudo systemctl restart xinetd
sudo systemctl enable xinetd
```
### NFS server
First install nfs-kernel-server:
```
sudo apt install nfs-kernel-server
```
Choose a user that DAFT will be used with and find it's ID (**uid**) and group ID numbers (**gid**):
```
id <user>
```
Choose a workspace folder that BBB will use to get the image to flash and also write logs to. It could be just your chosen users home folder or some other separate folder which the user has permission to write to. Add following lines to `/etc/exports` but change **/your/workspace** to match your workspace and **anonuid** and **anongid** numbers to match the chosen user:
```
sudo vim /etc/exports
```
<pre>
<b>/your/workspace</b> 192.168.0.0/16(crossmnt,rw,root_squash,anonuid=<b>1001</b>,anongid=<b>100</b>,sync,no_subtree_check)
/daft/support_img 192.168.0.0/16(crossmnt,rw,root_squash,anonuid=<b>1001</b>,anongid=<b>100</b>,sync,no_subtree_check)
/daft/bbb_fs 192.168.0.0/16(crossmnt,ro,root_squash,anonuid=<b>1001</b>,anongid=<b>100</b>,sync,no_subtree_check)
</pre>
Put changes in effect and restart and enable nfs-kernel-server:
```
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
sudo systemctl enable nfs-kernel-server
```
## Setting up hardware
### Setting Beaglebone Black to boot from NFS
Setting BBB to boot from NFS is done by changing `/uEnv.txt` file contents on a BBB image to this:
```
bootcmd=setenv autoload no; dhcp; setenv bootargs console=ttyO0,115200n8, root=/dev/nfs nfsroot=${serverip}:/daft/bbb_fs,vers=3 ro ip=${ipaddr}; tftp 0x81000000 bbb_fs/boot/vmlinuz-4.4.9-ti-r25; tftp0x80000000 bbb_fs/boot/dtbs/4.4.9-ti-r25/am335x-boneblack.dtb; bootz 0x81000000 - 0x80000000
uenvcmd=boot
```
You can use the default factory image inside the BBB or flash a working BBB image with uboot to SD card. If you want to use the image inside BBB just boot it and use [USB-serial cable](#usb-serial), ssh or HDMI mini cable, monitor and keyboard to change the file. 

If you want to use SD card you have to first boot BBB with the factory image and use following command on it to destroy its uboot files so it won't boot from those: 
```
dd if=/dev/zero of=/dev/mmcblk0 bs=4M count=10
sync
```

Working BBB image can be downloaded from [here](https://beagleboard.org/latest-images). To flash the image to the SD card first connect the SD card to the PC and check `lsblk` and/or `dmesg` to see the path to the SD card. Flashing the downloaded file to SD card can be done with these commands (change **bone-debian** to match the downloaded image and sd**X** to match your SD card path):
<pre>
cd ~/Downloads
unxz <b>bone-debian</b>.img.xz
sudo dd if=<b>bone-debian</b>.img of=/dev/sd<b>X</b> bs=8M status=progress
</pre>

### Connecting devices
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/daft_diagram.png?raw=true)

_Wiring diagram for hardware._

After everything else has been done hardware can be set up according to the picture above.
## Using DAFT

## DAFT hardware images
### USB-serial
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/usb_serial_cable.jpg?raw=true)
_USB-serial cable._

### Relays
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/relays.jpg?raw=true)
_Examples of the types of relays that work with BBB._