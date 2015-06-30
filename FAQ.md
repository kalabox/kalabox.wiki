### "ssh-ing" into the Kalabox VM and specific containers

To SSH into the Kalabox VM you can currently do something like this

```
kbox up
boot2docker --vm="Kalabox2" ssh
```

If you want to "SSH" or more accurately attach to a specific service/container you can do this.
```
# List all my containers
docker ps --all
docker exec -it CONTAINERNAME bash
```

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