If you need more then the 20 GBs VM disk size, then do the following:

```
cd ~/.kalabox/.provider
sudo nano profile
```

you can change # VM disk image size in MB (DiskSize = 20000) around line 33 to whatever you want.

destroy the VM (dont runt he uninstall script).
```
sudo nano /etc/resolvconf/resolv.conf.d/head && remove the kb2 namservers in that file
sudo resolvconf -u
kbox provision
```


