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

// Without manager (a new one will be created)
var app = new App(appPath);

// With manager (in case you already have one)
var app = new App(manager, appPath);
```

The app object is instantiated to build its data structures and so events can be emitted on the object.

Functionality like start, stop, etc... are handled by the `app.manager`. This includes tasks and listeners defined in application level plugins.


## Component

```
var cmp = require('./component.js');
var myComponent = new cmp.Component(app, componentKey, componentConfig);

// Create the container for this component
cmp.create(myComponent, function(){
  // done
});

// Start the container for this component
cmp.start(myComponent, function(){
  // done
});

// Stop the container for this component
cmp.stop(myComponent, function(){
  // done
});

// Kill the container for this component
cmp.kill(myComponent, function(){
  // done
});

// Remove the container for this component
cmp.remove(myComponent, function(){
  // done
});
```

A component object holds the data structures which is used to manage containers, including component level event handling on the `app` object. (The `container.js` module is strictly docker level container management. More on that later.)

The `componentConfig` above is defined in the `.kalabox/profile.json` file. It is the object which contains details about image. The `componentKey` is the property name of that object.

In the structure below, `db` would be a `componentKey` and its value is the `componentConfig`:
```
{
  ...
  "name": "d7-app",
  "components": {
    "db": {
      "image": {
        "name": "kalabox/mariadb",
        "build": true,
        "src": "dockerfiles/kalabox/mariadb"
      }
    },
    "php": {
      "image": {
        "name": "kalabox/php-fpm",
        "build": true,
        "src": "dockerfiles/kalabox/php-fpm"
      }
    }
  }
}

```
