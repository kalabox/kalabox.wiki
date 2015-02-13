**THIS IS CURRENTLY VERY EXPERIMENTAL. HERE MIGHT BE MONSTERS. USE AT YOUR OWN RISK**

This has only been tested on.

1. Ubuntu 14.04

## Installation:

1. Install NodeJS and npm
2. install VirtualBox 4.3+ (pick the one that best matches your distro) https://www.virtualbox.org/wiki/Linux_Downloads
3. Make sure `/usr/local/bin` is owned by you
4. Do this
```bash
cd ~
git clone git@github.com:kalabox/kalabox.git
cd kalabox
npm install

# link kbox executable
# USE FULL PATH TO bin
ln -s /home/pirog/Desktop/kalabox/bin/kbox.js /usr/local/bin/kbox
```
5. Add 10.13.37.42 to your list of DNS servers. either using the [GUI](http://askubuntu.com/questions/2321/what-is-the-proper-way-to-change-the-dns-ip) or resolv.conf
6. Run `kbox provision`
7. Add in some folder sharing
![screenshot from 2015-02-11 18 25 44](https://cloud.githubusercontent.com/assets/713424/6160709/9c2aa9a4-b21b-11e4-85c1-e2bf36ec6b8f.png)

and `kbox down && kbox up`

or `VBoxManage sharedfolder add "Kalabox2" --name "Users" --hostpath "/home"`

trying to get this into b2d-cli over at 
https://github.com/boot2docker/boot2docker-cli/pull/344

## Install and run an app

1. do the normal install for apps. You may want this:
```
{
  "appsRoot": "/home/pirog/Desktop/kalabox-app-examples"
}
```

If all goes well you should see something (even possibly an apache or nginx error) at http://pressflow7.kbox.

## Some known or potential issues

### Folder sharing

This is not yet supported in B2D so you need to do it manually. See above

### resolv.conf

Some distro of linux manage this file so your DNS servers may get overridden from time to time.

### Reinstalling

If you are uninstalling and reinstalling it seems like you may need to restart your machine after uninstall otherwise the SSH agent gets all wonky. Probably is a programmatic way to solve this but for now this is the resolution. 

## Rough uninstall steps

1. Visit 127.0.0.1:8080 and shutdown syncthing
2. run `boot2docker --vm="Kalabox2"`
3. Remove ~/.kalabox (might want to keep ~/.kalabox/kalabox.json`
4. Uninstall boot2docker (/usr/bin/local/boot2docker) and VirtualBox (Optional)
5. Remove 10.13.37.42 from your dns (Optional)
6. npm uninstall kalabox and unlink kbox executable from path (Optional)
