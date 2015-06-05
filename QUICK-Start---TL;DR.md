# TL;DR

This is how you install kalabox, create an app & sync it up with a D7 site hosted on Pantheon.  This will pretty much work with any host that has a git repo.

_Quick note: people are sometimes having weird issues happening (node perm issues, app dir not being created, etc), run this first: [NPM Doctor](https://github.com/mattgrill/NPM-Doctor) and it should alleviate all sadness._

```
$ npm install kalabox -g
$ kbox provision
$ cd ~/kalabox/apps
$ kbox create drupal -- -is

## Set options ##
? What will this app be called: <yoursitename>
? What major version of drupal: 7
? Php version? 5.4.40
? Major Drush version? 6
? Git username? Your Mom
? Git email? your@mom.com
```

_Go to pantheon make a backup of your site / export the DB, Dload the DB backup, extract it into~/kalabox_
```
$ cd <yoursitename>
```

_this is the git clone command from the dev instance, I replaced the long string obviously._

```
$ kbox git clone ssh://codeserver.dev.bc01dee7-000c@codeserver.dev.000xx.drush.in:2222/~/repository.git ./ 
$ kbox containers # grab the port number ie "3306/tcp=>32788"
$ mysql -u kalabox -h <yoursitename>.kbox -P 32788 kalabox < ~/kalabox/backup.sql
```

_you can add the files via kbox rsync, like this_

```
kbox rsync -rlvz --size-only --ipv4 --progress -e 'ssh -p 2222' dev.bc01dee7-000c@codeserver.dev.000xx.drush.in:2222:files/ sites/default/files/
```

go to <yoursitename>.kbox in your browser.

#FIN