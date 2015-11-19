Upgrading in Kalabox 0.10.x+ is pretty easy! Check out the brief guides for your installation method below.

## Binary installation

To upgrade Kalabox if you installed the binary just download the new binary and replace the old one (see [Installation Instructions](https://github.com/kalabox/kalabox/wiki/Normal-Installation)). Make sure you `chmod +x` if appropriate. The instant you run a command that requires upgrading you will be prompted to run `kbox update` to update any dependencies that are required. 

## NPM Install 

Run `npm install -g kalabox` to grab the latest version and then run `kbox update` when prompted.

## Developer install

Run `git pull` to grab the latest code for your version and then `npm install` inside of your source directory to refresh any node deps. Then run `kbox update` when prompted.  