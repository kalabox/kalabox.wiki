If you need more then the 20 GBs VM disk size, then do the following:

```
# On Windows you can use notepad.exe
cd ~/.kalabox/.provider # this will be sysProviderRoot in kbox config
vi profile
```

Change the VM disk image size in MB (DiskSize = 20000) around line 33 to whatever you want.

```
boot2docker --vm="Kalabox2" destroy
rm ~/.kalabox/provisioned # this will be sysConfRoot in kbox config
```

On Debian linux:
```
sudo nano /etc/resolvconf/resolv.conf.d/head && remove the kb2 namservers in that file
sudo resolvconf -u
```

And finally:
```
kbox provision
```


