**THIS IS CURRENTLY VERY EXPERIMENTAL. HERE MIGHT BE MONSTERS. USE AT YOUR OWN RISK**

This has only been tested on.

1. Windows 7 Professional SP1

## Installation:

1. Make sure you have installed NodeJS for Windows, especially with the mysysgit package.
2. Install Boot2docker for Windows v1.4.1+
3. Open up a Git Bash terminal and do the following stuff
```
cd ~/Desktop
git clone git@github.com:kalabox/kalabox.git
cd kalabox
npm install
```
4. Open up cmd.exe as an administrator and do the following.
```
cd C:\Users\bspears\AppData\Roaming\npm # may need to create this dir first
mklink kbox C:\Users\bspears\Desktop\kalabox\bin\kbox.js
```
5. Add 10.13.37.42/43 to the list of your DNS servers for your VBOX adapter. https://developers.google.com/speed/public-dns/docs/using
6. Run `node kbox provision`

## Install and run an app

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
4. Uninstall boot2docker and VirtualBox (Optional)
5. Remove `10.13.37.42` from your dns (Optional)
6. `npm uninstall` kalabox and unlink kbox executable from path (Optional)
