### Creating backups accessible from other containers
If you only need access to your backup from inside another container, you can store the backup in /backups/, which is persistent among all containers.

```
cd /path/to/app
kbox drush archive-dump default --destination=/backups/mysite.tar
kbox terminal
ls /backups/
# Should see backup here
```

### Creating backups accessible from your local machine
If you need access to your backup from your local machine (i.e. the machine you are running Kalabox on), you can store the backup in /src/, which is persistent among all containers and maps to the kalabox app directory on your local machine. 

```
cd /path/to/app
mkdir -p backups
kbox drush archive-dump default --destination=/src/backups/mysite.tar
ls backups/
# Should see backup here
```

(Note: Since /src/ is persistent, this archive is also accessible from inside other containers)
