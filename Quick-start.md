![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/complete_setup.jpg?raw=true)
_Completed DAFT hardware setup._

TODO: Short description of how DAFT works

Fewest mandatory steps to create Distributed Automatic Flasher Tester (DAFT) setup with one device under test (DUT) and a BeagleBone Black (BBB):

* [Get required hardware](#required-hardware)
* [Set up BeagleBone Black filesystem on a PC](#setting-up-beaglebone-black-filesystem-on-a-pc)
* [Configure nfs server, tftp server and dnsmasq on the PC](#configuring-required-services-on-the-PC)
* [Set up the hardware](#setting-up-hardware)
* [Use DAFT](#using-daft)

## Required hardware
![](https://github.com/skuusela/DAFT/blob/wiki/wiki_pictures/complete_setup_numbered.jpg?raw=true)
_1.USB to USB-mini cable 2.BeagleBone Black 3.Micro SD card 4.USB-Serial cable 5.Ethernet cable 6.BBB power supply 7.DUT power supply 8.Power jack extension cable 9.Relay 10.Dupont cables 11.DUT (Minnowboard MAX) 12.Micro SD card_

* PC with 2 network interfaces
* BeagleBone Black
* Micro SD card for BBB uboot (optional)
* Ethernet cable
* USB to USB-mini cable (should come with BBB)
* USB-serial cable (recommended for debugging BBB/DUT or for recording serial data from DUT)
* Device to test with: Joule or Minnowboard MAX/Turbot
* If DUT is Minnowboard (it has no internal storage), micro SD card or USB stick is required so testable image can be flashed to it
* Power supplies for BBB and DUT
* GPIO controllable relay and 3 dupont cables to connect it to BBB
* Barrel jack extension cable (so you don't have to cut power supply cable)

At the time of writing only Joule and Minnowboard MAX/Turbot are supported as device under test (DUT) but any PC like device with BIOS should work with small tweaks. Older version of the setup was also tested to work with Intel Edison, BeagleBone Black and Intel Galileo V2 but they require some work on the Beaglebone filesystem to make them work.

## Setting up BeagleBone Black filesystem on a PC

## Configuring required services on the PC

## Setting up hardware

## Using DAFT