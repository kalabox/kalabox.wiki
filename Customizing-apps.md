## Updating your app config

Most Kalabox apps worth their salt will make use of shared config so users can change basic settings of common services without having to rebuild their entire app with `kbox rebuild`.

In most apps you will see a `config` folder in the root of the app. This allows you to easily change the settings of your services. 

For example, if you have spun up a Backdrop app with `kbox create backdrop` you can go into `config/php/php.ini` and change the `memory_limit` to something else. Then a simple `kbox restart` and  and your new settings are there! This should work with most of the files in your config directory.

### Caveats

1. Beware though as not all apps have this feature! Consult the dockerfiles (which may be on the Docker registry) for each app to see how you can share your config like this.
2. YMMV for some settings
3. Kalabox may be managing some of the settings, for example, your drush aliases file.

### kbox restart vs. kbox rebuild

Generally if you are just changing the config of a particular service you can get the changes to take running `kbox restart`. If you are actually changing something about service itself such as the version of php-fpm to run or parts of the service itself you will want to run `kbox rebuild`. 
