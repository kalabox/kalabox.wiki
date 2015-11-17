This guide is for people interested in **contributing code** to Kalabox. If you want to help test Kalabox, please refer to the [Circle of Trust Testing Guide](https://github.com/kalabox/kalabox/wiki/Circle-of-Trust-Testing-Guide) for more info and **DO NOT USE THIS GUIDE**.

## Setting devMode on

You will likely want to turn devMode on (IMPORTANT: do this before doing anything else). This will make sure you are pulling all the latest code and containers from all relevant kalabox projects. It will also provide some additional helper commands so you can easily see logs or terminal into running containers.

To turn devMode on you can either set `KALABOX_DEV=true` in your environment or add the following to your `~/.kalabox/kalabox.json` file.

```json
{
"devMode": true
}
```

## Developer install requirements

You might want to check you have the following things installed before starting.

#### All OS

1. node/npm
2. git

### OSX

1. xCode

#### Debian

1. Build Essentials pacakge

#### Windows

1. Visual Studio


## Developer Install with NPM

Please make sure that you have installed [nodejs](http://nodejs.org/) first and that it has the [correct permissions](https://docs.npmjs.com/getting-started/fixing-npm-permissions). If you get `EACCESS` errors on `npm install` then schedule an appointment with the [Doc](https://github.com/mattgrill/NPM-Doctor).

```bash
npm install kalabox -g
```

## Developer Install with GIT

Please make sure that you have installed [nodejs](http://nodejs.org/) first! You also might want to make sure you have git installed especially on Windows.

```bash
# Get the code.
cd ~
git clone https://github.com/kalabox/kalabox.git
cd kalabox
npm install

# Link kbox executable.
# OSX/LINU
ln -s `pwd`/bin/kbox.js /usr/local/bin/kbox
# Windows
mklink kbox "echo %cd%"\bin\kbox.js # You may need to do this part in a separate "Run as Administrator" cmd.exe

# List your commands
kbox 
```

## Branching and development strategy

`v0.10` is the current development branch. *This means that the latest code in `v0.10` should be considered unstable and not suitable for day to day and/or "production" usage.* 

Tagged releases should be considered "stable". 

## Working on issues

Kalabox issues for all projects should be reported over at https://github.com/kalabox/kalabox/issues. 

We follow a [githubflow-ish model](https://guides.github.com/introduction/flow/). You might need to create a fork of the project first.

## Rolling a new release

Rolling a new release is as easy as creating a new tag for the correct release branch. Travis CI will automatically generate some packages for you and generate api docs and coverage reports. 

If you are on `master` and are rolling a new minor or major release you will want to first create a branch for the new minor/major version. If you are already on a versioned branch skip below the code example

Example for rolling a new minor version
```
git checkout v0.10 # Branches must be of the form vX.Y
git pull origin v0.10
git commit -m "NEW RELEASE" --allow-empty
git tag v0.10.6
git push origin v0.10 --tags
```

