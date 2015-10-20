Users can override some global configuration by putting a file called `kalabox.json` in the sysConfRoot (defaults to `~/.kalabox/`). You can also override system-wide or package kalabox with a override `kalabox.json` by putting it into the source directory. 

This is primarily useful for:

1. Using a vanity domain suffix like `*.bob`
2. Turning syncthing sharing off
3. Telling Kalabox to use your [custom backends](https://github.com/kalabox/kalabox/wiki/Pluggable-Backends) or [apps](https://github.com/kalabox/kalabox/wiki/Creating-custom-apps). 
4. Using custom external plugins
5. Changing the default location of various things.

**OVERRIDE WITH CAUTION**

Here is an example of the things you can override

```json
{
  "appRegistry": "/Users/mpirog/.kalabox/appRegistry.json",
  "apps": [
    "kalabox-app-pantheon@0.10.6"
  ],
  "appsRoot": "/Users/mpirog/kalabox/apps",
  "codeDir": "code",
  "configSources": [
    "/Users/mpirog/.kalabox/kalabox.json",
    "DEFAULT_GLOBAL_CONFIG",
    "ENV_CONFIG"
  ],
  "devMode": true,
  "domain": "kbox",
  "downloadsRoot": "/Users/mpirog/.kalabox/downloads",
  "engine": "kalabox-engine-docker@0.10.5",
  "engineRepo": "kalabox",
  "globalPluginRoot": "/Users/mpirog/kalabox/plugins",
  "globalPlugins": [
    "kalabox-core",
    "kalabox-dev",
    "kalabox-syncthing",
    "kalabox-app-pantheon"
  ],
  "home": "/Users/mpirog",
  "isBinary": false,
  "kalaboxRoot": "/Users/mpirog/kalabox",
  "kboxRoot": "/Users/mpirog/kalabox",
  "logLevel": "debug",
  "logLevelConsole": "info",
  "logRoot": "/Users/mpirog/.kalabox/logs",
  "needsUpdates": false,
  "os": {
    "type": "Darwin",
    "platform": "darwin",
    "release": "15.0.0",
    "arch": "x64"
  },
  "profile": "standard",
  "provisioned": false,
  "services": "kalabox-services-kalabox@0.10.4",
  "shareIgnores": [
    "*.7z",
    "*.bz2",
    "*.dmg",
    "*.gz",
    "*.iso",
    "*.jar",
    "*.rar",
    "*.tar",
    "*.tgz",
    "*.un~",
    "*.zip",
    ".*.swp",
    ".*DS_Store",
    ".DS_Store*",
    "._*",
    ".sass-cache",
    "Icon",
    "Thumbs.db",
    "ehthumbs.db"
  ],
  "sharing": true,
  "srcRoot": "/Users/mpirog/Desktop/work/kalabox",
  "stats": {
    "report": true,
    "url": "http://stats.kalabox.biz"
  },
  "sysConfRoot": "/Users/mpirog/.kalabox",
  "sysProviderRoot": "/Users/mpirog/.kalabox/.provider",
  "version": "0.10.4"
}
```
