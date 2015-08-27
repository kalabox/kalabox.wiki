# TL;DR

### [Pantheon App](https://github.com/kalabox/kalabox/wiki/QUICK-Start---TL;DR#pantheon-app)
### [Drupal App](https://github.com/kalabox/kalabox/wiki/QUICK-Start---TL;DR#drupal-app-1)

_Quick note: people are sometimes having weird issues happening (node perm issues, app dir not being created, etc), run this first: [NPM Doctor](https://github.com/mattgrill/NPM-Doctor) and it should alleviate all sadness._

_Another Note: You only need to install Kalabox and provision the first time_

#

## Pantheon App

### Step 1
```
$ npm install kalabox -g
$ kbox provision
$ cd ~/kalabox/apps
$ kbox create pantheon
? Pantheon dashboard email: trill@tronic.com
? Pantheon dashboard password: **********
? What do you want to do? Pull a pre-existing site from Pantheon
? Which site? winning
? Which environment? dev
? What will you call this monster you have created: winning
? Php version? 5.3.29
? Git username? Your Mom
? Git email? your@mom.com
```
From here you can chose a preexisting site, make a new one, etc.  
**Make sure the preexisting site has a dev backup!**

To run the site, cd into your app directory
```
$ cd ~/kalabox/apps/siteName
$ kbox start
```
#
## Drupal App

### Step 1
```
$ npm install kalabox -g
$ kbox provision
$ cd ~/kalabox/apps
```
_if you need to add settings, like $conf variables that normally go in settings.php, see Step 1A after this one_
```
$ kbox create drupal
```
If standard install is good, then run:
```
$ kbox create drupal -- -is

## Set options ##
? What will this app be called: yoursitename
? What major version of drupal: 7
? Php version? 5.4.40
? Major Drush version? 6
? Git username? Your Mom
? Git email? your@mom.com
```

```
$ cd yoursitename
```

### Step 1A
_**This step is if you need to add $conf variables and only ran kbox create drupal above.**_

_**If you ran kbox drupal -- -is, then skip down to Step 2.**_

Open up the kalabox.json in your app folder.  Replace this

```
    "kalabox-plugin-dbenv": {
      "settings": {
        "conf": {
          "pressflow_smart_start": 1,
        }
      }
    },
```

WITH (these are my standard settings I use on most sites)

```
    "kalabox-plugin-dbenv": {
      "settings": {
        "conf": {
          "pressflow_smart_start": 1,
          "file_temporary_path":"/tmp",
          "file_public_path":"sites/default/files",
          "file_private_path":"sites/default/files/private",
          "reroute_email_enable":1,
          "cache":0,
          "preprocess_css":0,
          "preprocess_js":0,
          "fetcher_environment":"local"
        }
      }
    },
```

Then run in your app folder:
```
$ kbox install && kbox start
```

### Step 2
_Go to pantheon make a backup of your site / export the DB, Dload the DB backup, extract it into~/kalabox_

_this is the git clone command from the dev instance, I replaced the long string obviously._

```
$ kbox git clone ssh://codeserver.dev.bc01dee7-000c@codeserver.dev.000xx.drush.in:2222/~/repository.git ./ 
```

### Step 3

```
$ kbox containers # grab the port number ie "3306/tcp=>32788"
$ mysql -u kalabox -h yoursitename.kbox -P 32788 kalabox < ~/kalabox/backup.sql
```

### Step 4

_you can add the files via kbox rsync, like this_

```
# Drupal 6/7
kbox rsync -rlvz --size-only --ipv4 --progress -e 'ssh -p 2222' ENV.SITEID@appserver.ENV.SITEID.drush.in:files/ sites/default/files/
# Drupal 8
kbox rsync -rlvz --size-only --ipv4 --progress -e 'ssh -p 2222' ENV.SITEID@appserver.ENV.SITEID.drush.in:files/ files/
```

go to yoursitename.kbox in your browser.

### Everyday Tips
To start up your site, go to the site folder and run the following commands:
```
kbox up
kbox start
```

If you get a fatal error regarding "Warning: PDO::__construct(): php_network_getaddresses", try "kbox restart"

#FIN