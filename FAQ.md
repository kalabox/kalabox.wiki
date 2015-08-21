### How do I use my own Git instead of "kbox git"?

1. In your "/code" folder edit ".stignore" and remove ".git".

2. In your main app folder edit "kalabox.json" and remove ".git" from the list in "shareIgnores" (make sure you get rid of the comma after "files" or you'll get a node error on trying any kbox commands).

3. Run "kbox restart"

4. It may take a few minutes for your code to sync from the virtual environment to your host machine, but once you can run "git status", you should be in business.

Some people see a bunch of uncommitted modified files upon running "git status" for the first time. Simply run "git reset --hard" to resolve the issue, although if you've already done work and haven't committed it yet, be careful!


### "ssh-ing" into the Kalabox VM and specific containers

To SSH into the Kalabox VM you can currently do so with the following commands

```
kbox up
boot2docker --vm="Kalabox2" ssh
```

If then you want to "SSH" or more accurately attach to a specific service/container you can follow up with:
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