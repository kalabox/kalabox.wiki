This guide is for people interested in **contributing code** to Kalabox. If you want to help test Kalabox, please refer to the [Circle of Trust Testing Guide](https://github.com/kalabox/kalabox/wiki/Circle-of-Trust-Testing-Guide) for more info and **DO NOT USE THIS GUIDE**.


## Quick start

1. Install needed dependencies

  Generally you just need:

  1. [Node LTS 4.2](https://nodejs.org/en/download/)
  2. [JXCore 3.x](http://jxcore.com/downloads/)
  3. git

  Check out our scripts over here https://github.com/kalabox/kalabox-ted/tree/master/scripts/build if you want   additional clarity

2. Install Kalabox with GIT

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

`v0.11` is the current development branch. *This means that the latest code in `v0.11` should be considered unstable and not suitable for day to day and/or "production" usage.* 

Tagged releases should be considered "stable". 

## Working on issues

Kalabox issues for all projects should be reported over at https://github.com/kalabox/kalabox/issues. 

We follow a [githubflow-ish model](https://guides.github.com/introduction/flow/). You might need to create a fork of the project first.

## Rolling a new release

Example for rolling a new version

```bash
# Increment the patch version, apply a tag and push to github
grunt prerelease

# Increment the patch version, apply a tag and push to github
grunt release

# Increment the minor version, apply a tag and push to github
grunt bigrelease
```

