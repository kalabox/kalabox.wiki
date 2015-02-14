**THIS IS CURRENTLY VERY EXPERIMENTAL. HERE MIGHT BE MONSTERS. USE AT YOUR OWN RISK**

This has only been tested on.

1. Windows 7 Professional SP1

## Installation:

1. Make sure you have installed NodeJS for Windows.
2. Extract the latest Kalabox code in `C:\Users\bspears\Desktop\kalabox` and then open cmd.exe to run
```
cd C:\Users\bspears\Desktop\kalabox
npm install
node bin\kalabox.js provision
```
3. Add `10.13.37.42` as a DNS server.

## Install and run an app

Open cmd.exe as an administrator to create a link to the kbox executable

```
cd C:\Users\bspears\AppData\Roaming\npm # may need to create this dir first
mklink kbox C:\Users\bspears\Desktop\kalabox\bin\kbox.js
```

**At this point you will probably want to switch over to the mysysgit bash instead of cmd.exe.**

If you do you will want to create a symlink for your kbox.js

1. Grab your app code
``` 
cd ~/Desktop
git clone https://github.com/kalabox/kalabox-app-examples.git
```
2. For now you will need to set this in `~/.kalabox/kalabox.json`
```
{
  "appsRoot": "C:/Users/bspears/Desktop/kalabox-app-examples"
}
```
3. Install and start app (using pressflow7 as our example here)
```
kbox pressflow7 install
kbox pressflow7 start
```

If all goes well you should see something (even possibly an apache or nginx error) at http://pressflow7.kbox.

## Some known or potential issues

### node-fileinput 

This is not currently supported on Win32. On `npm install` you may see this:

```
1670 error notsup Unsupported
1670 error notsup Not compatible with your operating system or architecture: fileinput@0.2.0
1670 error notsup Valid OS:    !win32
1670 error notsup Valid Arch:  any
1670 error notsup Actual OS:   win32
1670 error notsup Actual Arch: ia32
1671 error System Windows_NT 6.1.7601
1672 error command "c:\\Program Files (x86)\\nodejs\\node.exe" "c:\\Program Files (x86)\\nodejs\\node_modules\\npm\\bin\\npm-cli.js" "install" "--verbose"
1673 error cwd c:\Users\pirog\Desktop\kalabox
1674 error node -v v0.10.31
1675 error npm -v 1.4.23
1676 error code EBADPLATFORM
1677 verbose exit [ 1, true ]
```

For now you can swap this out in your package.json. This has already been done for you in v0.2.27+.

```
"fileinput": "https://github.com/kalabox/node-fileinput/tarball/master",
```

Issue is tracked here: https://github.com/koenbollen/node-fileinput/issues/2. So far this doesnt `seem` to make an impact on things.


### Rough uninstall steps

1. Visit `127.0.0.1:8080` and shutdown syncthing
2. run `boot2docker --vm="Kalabox2" destroy` in git-bash
3. Remove `~/.kalabox`
4. Uninstall boot2docker and VirtualBox and mysysgit (Optional)
5. Remove `10.13.37.42` from your dns (Optional)
6. `npm uninstall` kalabox and unlink kbox executable from path (Optional)
