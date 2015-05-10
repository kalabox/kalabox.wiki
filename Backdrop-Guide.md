## Overview

By default Kalabox can create Backdrop CMS apps. They are relatively optimized for BD with a multi-version php appserver and mariadb both running in separate containers.

Our default BD app has some nice config for APC, xdebug and other tools of that ilk. It also ships with git, drush, rsync and some environmental plugins so you can:

1. Run drush, git and rsync commands (with ssh key forwarding) right on your app. 
2. Specify your BACKDROP_SETTINGS environmental variable
3. Specify the php version you want your app to use.

## Creating a Backdrop app

```
cd /dir/i/want/my/app/to/live
kbox create backdrop -- --name="My App" -is
cd my-app
```

## Importing your Backdrop site into Kalabox

Eventually we will have easy commands so the robots do this for you but until now you can follow the manual import method:

### Import your code

### Import your database


This app will start with a database called `kalabox` and user `kalabox` with no password.

If you are importing a site and want to directly access the database you will need to find the outside port to use. You can do this by running `kbox containers`. If you are adding a large amount of code you might want to check on the status of syncthing over at `10.13.37.42:60008`

```json
{
  "id": "470fa7a966b672bcf0c85ab7281b3572d42e9b695e88186093dec57b1afb91c5",
  "name": "kb_backdrop_db",
  "app": "backdrop",
  "ports": [
    "3306/tcp=>49153"
  ],
  "running": true
}
{
  "id": "05071466eba2b76789dbcd66639bc5cf38e299be3b54d82592ea6ea6e6850fbd",
  "name": "kb_backdrop_appserver",
  "app": "backdrop",
  "ports": [
    "443/tcp=>49155",
    "80/tcp=>49156"
  ],
  "running": true
}
```

With this you can access your database from the outside with

```
host: backdrop.kbox
user: kalabox
password:
database: kalabox
port: 49153
```

You can import the DB via the CLI like this (when you have a local copy of said DB as well):
Make sure that you run kbox containers prior to this to get the port number as they change.

```
mysql -u kalabox -h example.kbox -P 49153 kalabox < ~/path/to/db.sql
```

If you are importing an especially large DB you may want to consider doing something like this
instead

```
gunzip < ~/path/to/db.sql | mysql -u kalabox -h example.kbox -P 49153 kalabox
```

### Import your files


Now visit `http://backdrop.kbox` in your browser. To add or edit code to your project you should now have a directory at called `code` inside of your app directory. 

## Backdrop plugins

Backdrop ships with five basic plugins.

1. [DB Environment](https://github.com/kalabox/kalabox-plugin-dbenv)
2. [Git](https://github.com/kalabox/kalabox-plugin-git)
3. [Drush](https://github.com/kalabox/kalabox-plugin-drush)
4. [Rsync](https://github.com/kalabox/kalabox-plugin-rsync)
5. [Rsync](https://github.com/kalabox/kalabox-plugin-php)

Please read about each to see the fun config options they have!

## Debugging

xdebug is set up on your php appserver. Here is an example SublimeText 2 config.
You may need to launch it in the browser the first time.

```json
{
  "folders":
  [
    {
      "path": "/local/path/to/my/code"
    }
  ],
  "settings":
  {
    "xdebug":
    {
      "max_children": 64,
      "max_depth": 16,
      "pretty_output": true,
      "path_mapping":
      {
        "/code/": "/local/path/to/my/code/"
      },
      "port": 9000,
      "url": "http://mysite.kbox/"
    }
  }
}
```
