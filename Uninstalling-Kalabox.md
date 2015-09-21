If you have installed a pre-0.10.0 version of Kalabox you might want to start by uninstalling to clean up the cruft from a previous install. Eventually there will be a `kbox destroy-everything` command but for now we have some nice scripts you can run that will do most of the heavy lifting. Uninstalling VirtualBox **is always optional** for these scripts.

**If you installed one of the binaries you will want to visit the [releases page](https://github.com/kalabox/kalabox/releases) to grab the appropriate script.**

If you installed with npm or in developer mode you will want to navigate to your source root. If you have done the developer install of Kalabox this will be the directory in which you did your `git clone`. If you did the npm install or do not know where your source root is you can run `kbox config` and your source root can be found in the aptly named `srcRoot` config key.


On OSX this would look like

```
kbox config | grep srcRoot
"srcRoot": "/Users/mpirog/Desktop/kalabox",
```

Go into the directory above and then run one of the following based on your OS.

```
# Windows using cmd.exe
scripts\uninstall-win32.bat
# You will need to manually uninstall VB and possibly reboot your machine.

# OSX using Terminal/iTerm/equivalent
./scripts/uninstall-darwin.sh

# Linux using Terminal or equivalent
./scripts/uninstall-linux.sh
```

On OSX you will get a menu something like this

```

Welcome to the Kalabox uninstaller script.

This script will destroy your current Kalabox build. If you want
to save your current build for later please either vagrant package
your existing build or export the relevant VirtualBox appliance.

MAKE SURE THAT YOU'VE EXITED THE KALABOX APP OR THIS WILL BLOW UP!!!
ALSO MAKE SURE YOU VISIT 127.0.0.1:60008 AND SHUTDOWN SYNCTHING

WHAT YOU WANT TO DO?

1. Remove all the things.
2. Forget this ever happened.

```

Choose option 1. You will be given another option later on in the uninstaller to uninstall VirtualBox (on Windows you will need to uninstall VB manually using Control Panel). **This step is 100% optional.**
