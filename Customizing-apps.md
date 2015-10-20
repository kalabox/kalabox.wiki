## Customizing your containers

Kalabox lets you build apps from local dockerfiles with use of the `--build-local` flag. This means that you can take advantage of all the dockerfile magic to add additional packages, vars or scripts. You can also change some pre-existing settings. Here is an example of adding some packages to the pantheon appserver.

### Example: Adding in a text editor 

Inside of your pantheon app you will see `dockerfiles/pantheon-appserver/Dockerfile`. Wipe reset our `FROM` instruction so we can get a clean start state. The below `Dockerfile` will inherit from our original pantheon appserver as a starting point. This is generally a good way to go but you can put whatever you want in here. 

```
# docker build -t kalabox/pantheon-appserver:mytag .

FROM kalabox/pantheon-appserver:v0.10.0

```

Now we can add in some basic instructions to get our preferred text editor

```
# docker build -t kalabox/pantheon-appserver:mytag .

FROM kalabox/pantheon-appserver:v0.10.0

RUN apt-get -y install vim

```

Bounce over to your app directory

```
cd /path/to/my/app
kbox rebuild -- --build-local
```

Your appserver will now have `vim` installed in it!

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
