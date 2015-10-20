As the Kalabox ecosystem grows you might want to mix and match your own backends, plugins and apps and then compile a custom binary for easy distribution. 

Here are some instructions to get you started. *You currently cannot cross compile so you will have to do this on each platform you desire.*

## Dependencies

You will want to install [jxcore](http://jxcore.com/downloads/) to do the compiling. You may need to install additional dependencies like Microsoft Visual Studio 2013 on Windows and various dev packages on linux. 

## Instructions

```bash
git clone https://github.com/kalabox/kalabox.git
git checkout v0.10 # or whatever branch you want to compile, for master set devMode=true
rm -rf node_modules
npm install --production
jx package bin/kbox.js bin/kbox --add "*.js,*.json,*.cmd,*.vbs" --slim "*.spec*,*test/*,.git/*" -native

# Your binary now lives in bin/kbox (bin/kbox.exe on DOZE)
bin/kbox
```