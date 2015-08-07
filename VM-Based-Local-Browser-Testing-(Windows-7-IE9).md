This guide is for Mac OS X, but may work on other operating systems.
This has only been tested and confirmed to work with Windows 7 IE9 virtualbox image. Grab yourself that or another VM from http://dev.modern.ie/tools/vms/mac/

***
## Get Kalabox IP

`ping your-app-name.kbox`

Note down the IP.  You can also enable bi-directional clipboard sharing in VirualBox to copy/paste it.

## Win7 IE9 VirtualBox

1. Open Windows Explorer
2. Go to Windows > system32 > drivers > etc
3. Right click on `hosts` and modify that files permissions to allow editing by normal users (or run command prompt as administrator and do the following via terminal).
4. Open the hosts file in notepad, and add an entry for your app:
`IP_OF_KALABOX  your-app-name.kbox`
5. Save hosts file
6. Close notepad, open your-app-name.kbox Internet Explorer and try to [have a nice day!](https://www.youtube.com/watch?v=uCg2BoKiuOM)!