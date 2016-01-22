Kalabox uses 6 core plugins by default. Without them Kalabox wouldn't do much of anything. These follow the batteries included but swappable principle. You can read more about plugin configuration over at the [configuration doc](https://github.com/kalabox/kalabox/wiki/Configuration)

1. [Core](https://github.com/kalabox/kalabox/wiki/Core-plugins#kalabox-docker-engine-kalabox-engine-docker)
2. [Docker Engine](https://github.com/kalabox/kalabox/wiki/Core-plugins#kalabox-docker-engine-kalabox-engine-docker)
3. [Cli](https://github.com/kalabox/kalabox/wiki/Core-plugins#kalabox-cli-kalabox-cli)
4. [Syncthing](https://github.com/kalabox/kalabox/wiki/Core-plugins#kalabox-syncthing-kalabox-syncthing)
5. [Services](https://github.com/kalabox/kalabox/wiki/Core-plugins#kalabox-services-kalabox-services)
6. Pantheon

Here is a brief overview of each plugin, what each does and how you can customize them. If you want to check out their codez, they live over [here](https://github.com/kalabox/kalabox/tree/v0.11/plugins).

### Kalabox Docker Engine (kalabox-engine-docker)

This is a special kind of plugin that implements the kalabox engine interface. Theoretically you could create an engine plugin for rkt or lxc, switch out kalabox-engine-docker and have things work the same using a different container backend. For more info on this special plugin check out the [engine docs](https://github.com/kalabox/kalabox/wiki/Container-engine-backend).

### Kalabox Core (kalabox-core)

Kalabox core does a few important things.

1. Defines basic kalabox commands like `start`, `stop` and `version`
2. Sets up a basic installer workflow that other plugins can tap into.

### Kalabox Cli (kalabox-cli)

Cli is a very simple but powerful module that allows users to easily add in "tooling" commands using a couple of simple config files. 

You can turn on the cli plugin in your app pretty easily by adding the following into your app's `kalabox.yml` plugin config

```yaml
pluginconfig:
  cli: 'on'
```

Once you do this Kalabox will look for two additional configuration files inside your app root directory: `kalabox-cli.yml`, `cli.yml`. The former is a docker-compose file that contains additional "tooling" containers you want to use and the latter contains metadata about how to set up specific "commands" you can run. Here is an example that adds a "git" command to your app. 

#### kalabox-cli.yml
```yml
#
# This contains additional services needed by the cli plugin.
#

#
# Basic cli tooling.
#
# This is a small alpine linux container that contains some basic and common
# cli tools like git, rsync and bash.
#
# It shares your entire user directory in at /usr. It also the same git config that you have set on your
# host
#
cli:
  image: kalabox/cli:dev
  volumes:
    - $KALABOX_ENGINE_HOME:/user
  volumes_from:
    - appserver
  environment:
    WEBROOT: /code
    TERM: xterm-color
    GIT_SSH_COMMAND: ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -o IdentityFile=/user/.ssh/id_rsa
    GIT_AUTHOR_NAME: $GIT_AUTHOR_NAME
    GIT_AUTHOR_EMAIL: $GIT_AUTHOR_EMAIL
    GIT_COMMITTER_NAME: $GIT_COMMITTER_NAME
    GIT_COMMITTER_EMAIL: $GIT_COMMITTER_EMAIL
  working_dir: /code
  stdin_open: true
  tty: true
```

#### cli.yml

```yml
#
# Cli plugin task definition
#
# If the cli plugin is enabled in kalabox.yml then this file will be
# used used to specify the tooling commands that this app can run.
#
# Each object defines a specific task. When a task is implemnented correctly
# it should show up when you run `kbox` inside of your app. T
#
# Tasks can use any of the services in kalabox-compose.yml, kalabox-cli.yml or
# other compose files you load with your app.
#
# Here is a general description of a task object
#
# commandname:
#
#   service: [service] - The service on which to run the command.
#
#   stripfirst: [true|false] - If your commandname key is different from the
#     entrypoint you might want to strip the commandname aka running `kgit git`
#     vs `kgit`.
#
#   entrypoint: [string|array] - The binary to use. This will default to the
#     entrypoint of the service.
#
#   description: [string] - A human readable description that will show up
#     on the CLI.
#
#   precmdopts: [string] - A string of options to insert between the entrypoint
#     and the command the user types.
#
#   postcmdopts: [string] - A string to append to the user entered command.
#
#
# NOTE: You will want to make sure your services correctly set relevant options
# such as sharing config files or the working directory.
#

#
# Adds a git command to your app.
#

#
# This will run relative to the working directory specified above.
#
git:
  service: cli
  description: Run a git command on your codebase
```

Now run `kbox` inside your app and you should see `kbox git` as an available command. 

### Kalabox Syncthing (kalabox-syncthing)

The syncthing plugin sets up code sharing between your host machine and a container so that you can edit the code that is being run. This is pretty straightforward by adding some config to your apps' kalabox.yml file.

```yml
pluginconfig:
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
    share: data:/code
    ignore:
      - "sites/default/files"
      - "files"
      - "wp-content/uploads"
      - "!*modules*"
```

Sharing will be set up when you start your app so if you set it on an already started app you might need to restart. Here are a few helpful sycnthing pointers

#### What is the current status of my sync?

You can check on the current status of your sync by loading up the syncthing GUI. Generally files move over fairly quickly during development but if you are doing an initial `kbox git clone` or `kbox rsync` it can take a bit depending on the size of your import. 

Navigate to either your local syncthing GUI or the one inside Kalabox by going to one or both of the following locations in your browser

```
127.0.0.1:60008 # Local
10.13.37.100:60008 # Kalabox
```

You should see blue text on a device or folder indicating that a sync is in progress. You will also see the percentage complete. As an FYI having the GUI open does slow down syncthing performance so after you check your sync you might want to close it down and check back later.

Once you see all green text you should be good to go!

#### My sync seems to be stuck, how do i unstuck it?

If you have altered a file and it doesn't seem to be showing up in your app or site you should first check the status of your sync by reading "What is the current status of my sync?". 

If you see any errors or warnings your best resolution is to restart syncthing on both ends. You can do this by clicking on the little gear icon on the top right of the GUI. If you see a file queued up for sync that doesn't appear to be syncing it might be best to restart in this case as well.

You also might want to make sure your app doesn't use a cache like varnish which will serve static HTML pages instead of your new code. 

### Kalabox Services (kalabox-services)

Kalabox services spins up a proxy and dns service so that you can get nice human readable names for your services. You can add entries to the proxy in your apps kalabox.yml file thusly:

```yml
pluginconfig:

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
      - port: 8888/tcp
        hostname: appserver
    edge:
      - port: 80/tcp
        default: true
      - port: 443/tcp
        default: true
        secure: true
```

### Kalabox Pantheon (kalabox-pantheon)

Kalabox Pantheon implements our "create" which enables it to build pantheon apps.  