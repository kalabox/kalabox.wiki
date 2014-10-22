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
var cmp = require('lib/component.js');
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


## Container

```
var container = require('lib/container.js');

// From component.js
// Creates a container and emits an event
container.create(component, function(){
  component.app.event('post-init-component', component);
  callback();
});
```

Containers should ultimately be manipulated at the component level, but above is an example of how the `component` module creates a container.

The code in this module should be as exclusive to docker related functionality as possible.


## Image

```
var image = require('lib/image.js');
image.pull({name:ubuntu});
```

Simple data objects defined in the `image` property of a component are passed into functions defined by the image module.

Similar to `container.js`, this module should be as exclusive to docker related functionality as possible.


## Config

`lib/config.js` is for dynamic configuration or config related processing that needs to be done after `config.json` has loaded. For example, default docker hosts are defined based on platform, if the config values have not been defined already in `config.json`.



