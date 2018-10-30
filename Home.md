Welcome to the docs wiki!

# Virtualbox

## Configuring Clipboard 

[Link](https://4sysops.com/archives/virtualbox-copy-and-paste-not-working/)

## Be able to use the connection of your Host
Virtualbox v5

1. Go to your Virtual Machine Settings -> Network -> Choose Adapter 1 
* set Attached to be equal to "Bridged Adapter"
* and Name that should be equal to your current active adapter on the Host. Check it by "ifconfig"

## Making Host service available on Guest.

Virtualbox v5

1. Go to Virtualbox menu File -> Host Network Manager. Then create new Host Network (everything by default).

2. Go to Virtual Machine Settings -> Network -> Choose Adapter 2 (actually any new) -> Check "Enable Network" option and choose:
* Attached to - Host Only Adapter
* Name - (should the one the you created in previous step)
Click OK :)
3. On your host machine (Mac OS) type "ifconfig" in console and press Enter. You should get the output something like:
```
vboxnet0: flags=8943<UP,BROADCAST,RUNNING,PROMISC,SIMPLEX,MULTICAST> mtu 1500
	ether 0a:00:27:00:00:00
	inet 192.168.56.1 netmask 0xffffff00 broadcast 192.168.56.2
```
Find the name of your created Host Network in step 1 and you need to get your ip address for that adapter

4. Use this ap address on your Guest to be able to reach your Host machine's services

## Be able to connect from your Host to Guest's webserver

[Article](https://aruljohn.com/info/virtualbox-access-guest-from-host-nat/)
