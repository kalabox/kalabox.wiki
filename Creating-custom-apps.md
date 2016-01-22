It's really easy to create your own custom app especially if you already have a `docker-compose` file you want to use. In the most trivial use case you only need two files to spin up an app. Here is a very basic example to start up a two container LEMP stack, set up sharing your code and making sure `appname.kbox` goes to the correct service.

## Basic LEMP example

### Directory structure

```
/appname
  kalabox.yml
  kalabox-compose.yml
```

### kalabox.yml

```yml
#
# Kalabox app configuration file
#
# This file contains the top level configuration for your app
# and for the plugins it contains. See inline below for more detail
# on each.
#

#
# This is the name of your app
#
name: excelleron5000

#
# This tells Kalabox the kind of app. Not really required in this example.
#
type: myapptype

#
# This is an array of the plugins that a Kalabox app implements. By default
# Kalabox will look for plugins in the current directories:
#
#   Inside of Kalabox source/binary
#
#     1. ./node_modules/*
#     2. ./plugins
#
#   Relative to the root of your app directory
#
#     1. ./node_modules/*
#     2. ./plugins/*
#
#   In the global plugin directory
#
#     1. ~/.kalabox/plugins
#
# Drop a plugin in one of these locations and then add it to the plugins array
# below. Example:
#
#   plugins:
#     - kalabox-plugin-pantheon
#     - my-wicked-awesome-plugin
#
# plugins:
#  - my-plugin

#
# This contains configuration for each plugin that Kalabox uses for
# app. "cli", "syncthing" and "services" are all core Kalabox plugins.
#
# Read more inline below for options on each.
#
# It is also worth noting that changing these options may cause your Pantheon
# app to misbehave.
#
pluginconfig:

  #
  # cli plugin config.
  #
  # The cli plugin allows users to specify which tooling
  # options they want available for their app. This is a great way to get
  # your team using the exact same tools that make the most sense for this
  # app.
  #
  # Options:
  #   cli: [on|off] - Turns the Kalabox cli plugin on or off for this app.
  #
  # The cli plugin will also install the services in the kalabox-cli.yml file
  # and also load tasks that live in the cli.yml file. Check out both
  # those files for more options.
  #
  cli: off

  #
  # sharing plugin config.
  #
  # The sharing plugin shares your apps code between the Kalabox VM and
  # your host. Generally you are going to want this on.
  #
  # Options:
  #
  #   share: [service:directory] - Tells Kalabox what service and directory
  #     to share. Generally you will want this to be your webroot
  #
  #   codeDir: [path relative to appRoot] - If you want your code to live on
  #     your host in a different directory than 'code' you can specify that here
  #
  #   ignore: [array of paths] - These are paths that sharing will ignore.
  #     Generally you will not want to share massive amounts of static assets.
  #
  syncthing:
    share: appserver:/code
    ignore:
      - "sites/default/files"
      - "files"
      - "wp-content/uploads"
      - "!*modules*"

  #
  # services plugin config.
  #
  # The services plugin provides domain resolution and proxying for specific
  # services. This will use the global config "domain" key as the DNS suffix.
  # By default this is 'kbox'.
  #
  # Options:
  #   Objects keyed by service name containing a list of proxy objects.
  #
  #   Proxy Object:
  #     - port: [port/protocal] - The exposed service port and protocol
  #     - hostname: [string] - the hostname in HOSTNAME.appname.domain
  #     - default: [true|false] - will use appname.domain as the hostname
  #     - secure: [true|false] - http vs https.
  #
  services:
    appserver:
      - port: 80/tcp
        default: true

```

### kalabox-compose.yml


```yml
#
# Kalabox compose file
#
# This contains a basic LEMP stack. This
# is a docker-compose file so please check out the compose file documentation
# over at https://docs.docker.com/compose/compose-file/.
#
# There are, however, a few caveats to take into account kalabox-compose.ymls
#
#   1. It is probably a bad idea to use the `container_name` key.
#
#   2. You can run `kbox env` inside of your app for a list of environmental
#      variables that you can use inside of this compose file.
#
#   3. Ports need to be exposed to the host on the outside using
#
#      ports:
#       - "PORTNUMBER"
#
#      Otherwise they are not usable in the services plugin.
#
#    4. The config directory in your app root contains a lot of
#       service config that is shared into each service. This is all
#       editable directly and should take on a `kbox restart`.
#

appserver:
  image: kalabox/php-appserver:$KALABOX_IMG_VERSION
  hostname: $KALABOX_APP_HOSTNAME
  ports:
    - "80"
  links:
    - db:database
db:
  image: kalabox/mariadb:$KALABOX_IMG_VERSION

```

Go into the app directory and run `kbox start`. Magic will happen and then you should be able to access your site at `appname.kbox` and there will be a "code" directory in your app where you can `git clone` your codebase.

## Advanced app creation 

Here are some resources to help with advanced custom app creation.

1. [Plugin guide](https://github.com/kalabox/kalabox/wiki/Plugin-System)
2. [Pantheon app](https://github.com/kalabox/kalabox-app-pantheon)
3. [Core plugins](https://github.com/kalabox/kalabox/wiki/Core-plugins)
