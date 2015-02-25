
## Plugins

Kalabox also comes with a plugin system which allows for users to grab additional contrib functionality from npm or to write their own global or app specific plugins. Kalabox drinks its own plugin system to implement the CLI so you can check out the plugin folder for some examples.

Here are some of the fun things you can use in your plugins and some basic examples. Each plugin can register tasks, can grab some dependencies to use and can tap into various events. These are detailed below.

### Dependencies

Each plugin can tap into various registered dependencies for usage within the plugin. Here is a brief description of some of the currently available dependencies.

```js
// Usually either 'cli' or 'gui'
deps.register('mode', kbox.core.mode.set('cli'));

// A shell module to exec some commands
deps.register('shell', shell);

// Events to hook into
deps.register('events', kbox.core.events);

// Arguments and options specified on the CLI
deps.register('argv', argv);

// To add/remove/inspect tasks
deps.register('tasks', tasks);

// The global Kalabox config
var globalConfig = config.getGlobalConfig();
deps.register('globalConfig', globalConfig);

// An alias for the global Kalabox config
deps.register('config', globalConfig);

// All the methods on the engine
kbox.engine.init(globalConfig);
deps.register('engine', kbox.engine);

// All the methods on the services
kbox.services.init(globalConfig);
deps.register('services', kbox.services);

// The provider module being used
deps.register('providerModule', engine.getProviderModule());

// Host and port config for the engine
deps.register('engineConfig', config)
```

Example of a simple plugin using some dependencies.

```js
// Dependencies get put into the function signature
module.exports = function(engine, events, tasks, services) {

  // Super awesome plugin code

};
```

### Tasks

You can also register specific tasks that do specific things. Registering tasks is fairly straightforward. Here is how we define a task to provision Kalabox.

```js
'use strict';

var installer = require('./installer.js');

module.exports = function(tasks) {

  tasks.registerTask('provision', function(done) {
    installer.run(done);
  });

};
```

### Events

One of the more powerful parts of plugins is the ability to hook into various events that are emitted during the Kalabox runtime. Here is a list of current events that you can hook into. We likely will add more in the future.

```js
// App events
// These events all get the app object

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

module.exports = function(events) {

  events.on('post-start-component', function(component) {
    if (component.key === 'db') {
      console.log('A BRITISH TAR IS A SOARING SOUL!')
    }
  });

}
```