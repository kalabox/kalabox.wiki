
### "ssh-ing" into the Kalabox VM and specific containers

To SSH into the Kalabox VM you can currently do so with the following commands

```
kbox up
boot2docker --vm="Kalabox2" ssh
```

If then you want to "SSH" or more accurately attach to a specific service/container you can [turn devMode on](https://github.com/kalabox/kalabox/wiki/Contribution-Guide#setting-devmode-on) and then run the `kbox terminal` command on a running container of your choosing.

### Removing orphaned containers

```
# Make sure kbox vm is on
kbox up
# SSH into the Kalabox VM
boot2docker --vm="Kalabox2" ssh
# List all your containers
docker ps --all
# Remove a container
docker rm -f kb_appname_service
```