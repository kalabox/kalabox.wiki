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

You can do a fair amount of updating with the `kbox update` command. 

```
cd /my/app/dir
kbox update
```

During the update process you will want to say yes to rebuilding your app.  

#### Caveats

1. Please note that updating a pre-0.7.0 app maybe result in losing your database so **please do a backup first**.
2. If you are upgrading minor versions of Kalabox core you may want to consider bumping your plugin versions to match as well ie moving `"kalabox-plugin-dbenv": "~0.5.0"` to `"kalabox-plugin-dbenv": "~0.6.0"` in your package.json.
3. You may also need to make sure your `kalabox.json` options are up to date. For example if you are upgrading your phpappserver container you may want to make sure you are not specifying an outdated version of php in your config.


