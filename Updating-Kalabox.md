1. [Automatic Updating](#automatic-updating)
2. [Manual Updating](#manual-updating)
3. [App Updating](#app-updating)

### Automatic Updating

If you've installed a post `0.6.0` version of Kalabox you can make use of our auto-updating functionality to make sure you have all the newest images and versions of dependencies. Doing this is pretty easy

```
npm install kalabox -g # or git pull from master & npm install if you installed with git
kbox provision
```

### Manual Updating

If you've installed a pre `0.6.0` version of Kalabox you will need to do a little extra to get all the new stuff.

```
npm install kalabox -g # or git pull from master & npm install if you installed with git
touch <sysConfRoot>/provisioned # run kbox config to find your sysConfRoot
kbox provision
```

If this doesn't work your best bet is to probably do an [uninstall](https://github.com/kalabox/kalabox/wiki/Uninstalling-Kalabox) and reinstall.

### App Updating

Eventually there will be a `kbox update` command to run inside your app directories to get them all up to date. Until then you need to do a manual update the dance of which goes down like this.

1. Update your `package.json` to reflect the new minor version of kbox you are using. If you are upgrading your app from kbox `0.5.0` to kbox `0.6.0` you will want change this:

```json
{
  "name": "kalabox-app-drupal7",
  "version": "0.0.0",
  "description": "A simple Drupal7 app",
  "license": "MIT License",
  "dependencies": {
    "kalabox-plugin-dbenv": "~0.5.0",
    "kalabox-plugin-drush": "~0.5.0",
    "kalabox-plugin-git": "~0.5.0",
    "kalabox-plugin-rsync": "~0.5.0"
  }
}
```

into this:

```json
{
  "name": "kalabox-app-drupal7",
  "version": "0.0.0",
  "description": "A simple Drupal7 app",
  "license": "MIT License",
  "dependencies": {
    "kalabox-plugin-dbenv": "~0.6.0",
    "kalabox-plugin-drush": "~0.6.0",
    "kalabox-plugin-git": "~0.6.0",
    "kalabox-plugin-rsync": "~0.6.0"
  }
}
```

And then do the actual update:

```
cd /my/app/dir
rm -rf node_modules
npm install
```

This will only update your node deps and plugins for now. You will have to manually grab any new containers.