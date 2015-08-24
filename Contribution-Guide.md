## Developer Install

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

# Provision the box
kbox provision
```

## Branching and development strategy

`master` is the development branch. *This means that the latest code in `master` should be considered unstable and not suitable for day to day and/or "production" usage.* 

When a new minor or major version (aka 0.X.0 or X.0.0) is released a new branch will be created for that release and that branch will be considered the current, recommended and stable release. Subsequently, that branch will only take bug fixes and `master` will take both bug fixes and new features. Bug fixes should be rolled against master first if applicable and then backported to the stable release if needed/decided upon.

## Working on issues

Kalabox issues for all projects should be reported over at https://github.com/kalabox/kalabox-issues/issues. Feature development happens in the `master` branch. Bug fixes for current or previous versions generally happen in master first and are then backported to the current or previous version as required. 

We follow a [githubflow-ish model](https://guides.github.com/introduction/flow/). You might need to create a fork of the project first.