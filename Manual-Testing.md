This should be tested on OSX, Linux and Windows.

## Provisioning

1. Does it work without error?
```
cd /kalabox/git/repo
./scripts/uninstall-{win32|darwin|linux}.sh
rm -rf node_modules
npm install
kbox provision
```

## App Installation

1. Does it work?
2. Can i visit site in browser?
3. Can i sync a file?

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