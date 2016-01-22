Kalabox has a special "development" mode which forces it to use the most up to date versions of all the things it needs. Development mode also causes kalabox to load `development.yml` instead of `kalabox.yml`. 

Setting dev mode is done by setting the environmental variable `KALABOX_DEV` to true. If you don't know how to do this reliably here are some setup instructions.  

### Mac OSX/Linux

```bash
echo "export KALABOX_DEV=true" > $HOME/.profile
source $HOME/.profile
```

### Windows (via Powershell)

```
[Environment]::SetEnvironmentVariable("KALABOX_DEV", "true", [EnvironmentVariableTarget]::User)
```

