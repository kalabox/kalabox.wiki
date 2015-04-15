
## Plugins

Kalabox also comes with a plugin system which allows for users to add additional contrib functionality from npm or to write their own global or app specific plugins. Kalabox drinks its own plugin system to implement the CLI so you can check out the plugin folder for some examples.

While there is no programmatic distinction between plugins you can generally group plugins into one of three categories. 

**[Pluggable backends](https://github.com/kalabox/kalabox/wiki/Pluggable-Backends)**

Custom backends to power the Kalabox container engine and core support services.

**Tooling**

Good examples of this would plugins to add things like Drush or Grunt to your app. 

**Integrations**

This would be integration with deployment targets or places you can pull sites from ie Pantheon, Azure, github, jenkins, etc.

Here are some of the fun things you can use in your plugins and some basic examples. Each plugin has access to the [kbox](http://api.kalabox.me/) (documentation not complete) object which can allow you do stuff like this

1. 

### KBOX and APP objects

Each plugin can use the KBOX object which contains various methods to access config, tasks, events, the container engine and other things. The APP object contains mostly the config for your app. Here is a brief description of the KBOX object. You can read more about it at api.kalabox.me.

```js
// Usually either 'cli' or 'gui'
kbox.core.mode;

// Events to hook into
kbox.core.events;

// Arguments and options specified on the CLI
kbox.core.deps.lookup('argv');

// To add/remove/inspect tasks
kbox.core.tasks;

// The global Kalabox config
kbox.core.deps.lookup('globalConfig');

// All the methods on the engine
kbox.engine;

// All the methods on the services
kbox.services;

```

Example of a simple app plugin.

```js
// Dependencies get put into the function signature
module.exports = function(kbox, app) {

  // Super awesome plugin code

};
```

Example of a simple global plugin.

```js
// Dependencies get put into the function signature
module.exports = function(kbox) {

  // Super awesome plugin code

};
```

### Tasks

You can also register specific tasks that do specific things. Registering tasks is fairly straightforward. Here is how we define a task to provision Kalabox.

```js
'use strict';

var installer = require('./installer.js');

module.exports = function(kbox) {

  kbox.core.tasks.registerTask('provision', function(done) {
    installer.run(done);
  });

};
```

### Events

One of the more powerful parts of plugins is the ability to hook into various events that are emitted during the Kalabox runtime. Here is a list of current events that you can hook into. We likely will add more in the future.

```js
// App events
// These events all get the app object

var events = kbox.core.events;

// Runs before an app is installed
events.emit('pre-install', app, callback);
// Runs after an app is installed
events.emit('post-install', app, callback);
// Runs before an app is started
events.emit('pre-start', app, callback);
// Runs after an app is started
events.emit('post-start', app, callback);
// Runs before an app is stopped
events.emit('pre-stop', app, callback);
// Runs after an app is stopped
events.emit('post-stop', app, callback);
// Runs before an app is uninstalled
events.emit('pre-stop', app, callback);
// Runs after an app is uninstalled
events.emit('post-stop', app, callback);

// Component events
// These events all get the component object
events.emit('pre-install-component', component, callback);
// Runs after an component is installed
events.emit('post-install-component', component, callback);
// Runs before an component is started
events.emit('pre-start-component', component, callback);
// Runs after an component is started
events.emit('post-start-component', component, callback);
// Runs before an component is stopped
events.emit('pre-stop-component', component, callback);
// Runs after an component is stopped
events.emit('post-stop-component', component, callback);
// Runs before an component is uninstalled
events.emit('pre-stop-component', component, callback);
// Runs after an component is uninstalled
events.emit('post-stop-component', component, callback);
```

And a great events example that prints a Gilbert and Sullivan lyric to console after every database container is started.

```js
'use strict';

module.exports = function(kbox) {

  kbox.core.events.on('post-start-component', function(component) {
    if (component.key === 'db') {
      console.log('A BRITISH TAR IS A SOARING SOUL!')
    }
  });

}
```