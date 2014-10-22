## Manager

```
var manager = require('lib/manager.js');
```

The role of the manager module is to:
- Persist data (over a single run)
- Load and invoke tasks
- Load plugins (register their tasks and setup their listeners)

When 'manager' is loaded, does a few things:
- Loads kalabox configs `manager.kconfig`
- Exposes task array `manager.tasks` and a method for apps to register tasks. `manager.registerTask()`
- Creates a plugins array for persistence. `manager.plugins`
- Loads global plugins defined in `config.json`

Apps (`lib/app.js`) depend on the manager for plugin management. The manager is available to an app object as `app.manager`.

## App

```
var App = require('lib/app.js');

// Without manager
var app = new App(appPath);

// With manager (in case you already have one)
var app = new App(manager, appPath);
```


