**THIS IS CURRENTLY VERY EXPERIMENTAL. HERE MIGHT BE MONSTERS. USE AT YOUR OWN RISK**

This has only been tested on.

1. Ubuntu 14.04
2. Ubuntu 12.04

###DNS
Add 10.13.37.42 to your list of DNS servers. either using the [GUI](http://askubuntu.com/questions/2321/what-is-the-proper-way-to-change-the-dns-ip) or resolv.conf

## Some known or potential issues

### resolv.conf

Some distro of linux manage this file so your DNS servers may get overridden from time to time.

### Reinstalling

If you are uninstalling and reinstalling it seems like you may need to restart your machine after uninstall otherwise the SSH agent gets all wonky. Probably is a programmatic way to solve this but for now this is the resolution. 

