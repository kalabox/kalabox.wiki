This should be tested on OSX, Linux and Windows.

## Provisioning

1. Does it work without error?
```
cd /kalabox/git/repo
./scripts/uninstall-{win32|darwin|linux}.sh
rm -rf node_modules
rm -rf ~/.kalabox
npm install
kbox provision
```

## App Installation

1. Does it work?

```
git clone https://github.com/kalabox/kalabox-app-examples.git
cd kalabox-app-examples/drupal7
kbox install
```

If you already have cloned the repo you might want to make sure you have uninstalled all your apps and removed their `node_modules` and `code` folders.

2. Can i visit site in browser?

```
kbox start
# OSX
curl drupal7.kbox
# Debian
# research required
```

should return "no input file specified."

3. Can i sync a file?

```
cd /path/to/app
cd code
touch me
boot2docker --vm="Kalabox2" ssh
docker exec -i -t kb_drupal7_appserver bash
cd /data
ls -lsa
# should see file called me
touch you
exit
exit
ls -lsa 
# should see file called you
```

## Plugin Testing

### Git

1. git clone
2. git add
3. git commit
5. git push
6. above with ssh

### Rsync

1. download files from somewhere
2. push files to somewhere

### DB Env

1. does container have ENV set correctly 

### Drush?