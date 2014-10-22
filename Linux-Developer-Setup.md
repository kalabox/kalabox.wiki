## Install the latest Docker

**Note:** **If you are removing an old version of Docker first**, there may be large files left in `/var/lib/docker`. You may want to purge those files for some disk space. If you have a hard time deleting those files, then restart after you uninstall and try again. **Be warned, this wipes all existing image and container data**

This has been tested on Ubuntu 14:04. Check the documentation for the latest docs and information for other versions. http://docs.docker.com/installation/ubuntulinux/#ubuntu-trusty-1404-lts-64-bit

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
sudo sh -c "echo deb https://get.docker.com/ubuntu docker main > /etc/apt/sources.list.d/docker.list"
sudo apt-get update
sudo apt-get install lxc-docker
```

## Configure

Un-comment the line below in `/etc/default/docker`
```
DOCKER_OPTS="--dns 8.8.8.8 --dns 8.8.4.4"
```

Update the startup adding `DOCKER_OPTS` in `/etc/init.d/docker`
```
DOCKER_OPTS="--bip=172.17.42.1/16 --dns=172.17.42.1 -H unix:///var/run/docker.sock"
```

Restart docker
```
service docker restart
```

## Run the Setup

From the base directory of the `kalabox/kalabox` project:
```
cd bin
./setup_linux
```

This is going to take a while if you haven't pulled or built the images previously.

Note: You can always go back and run this script again if you would like to start-over, or re-build the core images. If you do this, you should remove all your existing apps first.


## Confirm

Once complete, you should be able to run a `docker ps` and see a few containers running beginning with `kalabox_`.


## Run an app

```
cd app_examples/d7-app
kbox build
kbox init
kbox start
```

## Known issues

DNS to http://d7-app.kbox is not resolving correctly for some reason.

Run a `docker ps` and look for the http port that is mapped from port 80.  You can bypass that level of DNS and still load your app by going to http://localhost:<port>.
