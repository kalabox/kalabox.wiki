## Overview

By default Kalabox can create Drupal 6/7/8 apps. They are relatively optimized for Drupal with a multi-version php appserver and mariadb both running in separate containers.

Our default Drupal app has some nice config for APC (php 5.3 && php 5.4), OPCache (php 5.5), xdebug and other tools. It also ships with git, drush, rsync and some environmental plugins so you can:

* Run drush, git and rsync commands (with ssh key forwarding) right on your app. 
* Specify the php version you want your app to use.

## Creating a Drupal app

_If you want to add your $conf information to your pressflow / kalabox.json settings add them prior to running the commands below, otherwise you will need to run kbox rebuild on your app_

```
cd /dir/i/want/my/app/to/live (usually ~/kalabox/apps)
kbox create drupal -- --name="My App" -is
Select your version of Drupal
Select your version of PHP (defaults to what is standard for picked Drupal Version)
Enter your GIT name / email
cd my-app
```

## Importing your Drupal site or app into Kalabox

Eventually we will have easy commands so the robots do this for you but until now you can follow the manual import method:

### Import your code **(required)**

The easiest way to do this is with the git plugin but you can also directly extract an archive into your `code` directory.

#### Git

```
cd my-app
kbox git clone https://your.git.path/repo.git ./
```

If you are adding a large amount of code you might want to check on the status of syncthing over at `10.13.37.42:60008`

#### Ye Olde Tyme DL

1. Download an archive of [drupal](https://www.drupal.org/project/drupal) or your site 
2. Extract the contents of the archive into `my-app/code`.

## Using the git, rsync and drush plugins