### "Sshing" into the Kalabox VM and specific containers

To SSH into the Kalabox VM you can currently do something like this

```
# SSH into the Kalabox VM
boot2docker --vm="Kalabox" ssh
```

If you want to "SSH" or more accurately attach to a specific service/container you can do this.



### Removing orphaned containers

```
# SSH into the Kalabox VM
boot2docker --vm="Kalabox" ssh
# List all your containers
docker ps --all
# Remove a container
docker rm -f kb_appname_service
```