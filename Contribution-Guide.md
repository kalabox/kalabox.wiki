## Developer Install

Please make sure that you have installed [nodejs](http://nodejs.org/) first!

### OSX / Linux

```bash
cd ~
git clone https://github.com/kalabox/kalabox.git
cd kalabox
npm install

# link kbox executable.
# NOTE: you may have to remove /usr/local/bin/kbox first!
ln -s `pwd`/bin/kbox.js /usr/local/bin/kbox

kbox provision
```

### Windows

Extract the latest Kalabox code in `C:\Users\bspears\Desktop\kalabox` and then open cmd.exe **as an administrator** to run

```bash
cd C:\Users\bspears\Desktop\kalabox
npm install
node bin\kbox.js provision

# link kbox executable
cd C:\Users\bspears\AppData\Roaming\npm # may need to create this dir first
mklink kbox C:\Users\bspears\Desktop\kalabox\bin\kbox.js

```

When the install is done you will probably want to open up a mysysgit bash shell to run your kalabox commands.

Start by turning on kbox with `kbox up`