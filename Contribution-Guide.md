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

## Working on issues

Kalabox issues for all projects should be reported over at https://github.com/kalabox/kalabox-issues/issues. 

## Contributing 

We follow a [github flow model](https://guides.github.com/introduction/flow/). You might need to create a fork of the project first.