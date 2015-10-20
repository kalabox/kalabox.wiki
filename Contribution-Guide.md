This guide is for people interested in **contributing code** to Kalabox. If you want to help test Kalabox, please refer to the [Circle of Trust Testing Guide](https://github.com/kalabox/kalabox/wiki/Circle-of-Trust-Testing-Guide) for more info and **DO NOT USE THIS GUIDE**.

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

`master` is the development branch. *This means that the latest code in `master` should be considered unstable and not suitable for day to day and/or "production" usage.* 

When a new minor or major version (aka 0.X.0 or X.0.0) is released a new branch will be created for that release and that branch will be considered the current, recommended and stable release. Subsequently, that branch will only take bug fixes and `master` will take both bug fixes and new features. Bug fixes should be rolled against master first if applicable and then backported to the stable release if needed/decided upon.

## Setting devMode on

You will likely want to turn devMode on. This will make sure you are pulling all the latest code and containers from all relevant kalabox projects. It will also provide some additional helper commands so you can easily see logs or terminal into running containers.

To turn devMode on you can either set `KALABOX_DEV=true` in your environment or add the following to your `~/.kalabox/kalabox.json` file.

```json
{
"devMode": true
}
```

## Working on issues

Kalabox issues for all projects should be reported over at https://github.com/kalabox/kalabox-issues/issues. Feature development happens in the `master` branch. Bug fixes for current or previous versions generally happen in master first and are then backported to the current or previous version as required. 

We follow a [githubflow-ish model](https://guides.github.com/introduction/flow/). You might need to create a fork of the project first.

## Rolling a new release

Rolling a new release is as easy as creating a new tag for the correct release branch. Travis CI will automatically generate some packages for you and generate api docs and coverage reports. 

If you are on `master` and are rolling a new minor or major release you will want to first create a branch for the new minor/major version. If you are already on a versioned branch skip below the code example

Example for rolling a new minor version
```
git checkout master
git checkout -b v0.10 # Branches must be of the form vX.Y
git tag v0.10.0
git push origin v0.10 --tags
```

If you are already on a versioned branch (aka `v0.9` or `v0.11`) all you need to do is create a tag of the form (0.X.Y) where X is the same number as the branch you are on. If you create a tag not of this form a new release will not be rolled and packages will not be generated. This can be useful for tagging new mid-release docker images.

Example for rolling a new patch version
```
git checkout v0.10 # Branches must be of the form vX.Y
git tag v0.10.4
git push origin v0.10 --tags
```

When you are done make sure you create a new release in github detailing the changes and/or issues resolved in this release. 

