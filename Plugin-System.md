
## Plugins

Kalabox also comes with a plugin system which allows for users to add additional contrib functionality from npm or to write their own global or app specific plugins. Kalabox drinks its own plugin system to implement the CLI so you can check out the plugin folder for some examples.

While there is no programmatic distinction between plugins, you can generally group plugins into one of four categories. 

#### Pluggable backends

[Custom backends](https://github.com/kalabox/kalabox/wiki/Pluggable-Backends) to power the Kalabox container engine and core support services.

#### Apps

These are start states for specific kinds of apps such as [Drupal](https://github.com/kalabox/kalabox-app-drupal) or [Backdrop](https://github.com/kalabox/kalabox-app-backdrop). 

Eventually these could also be things like

* Pantheon 
* Kalamuna
* Laravel
* Ruby
* FrontPage 97

#### Tooling

Good examples of this would plugins to add things like [Drush](https://github.com/kalabox/kalabox-plugin-drush), [Git](https://github.com/kalabox/kalabox-plugin-git) or Grunt to your app. 

#### Push/Pull Integrations

This would be integration with deployment targets or places you can pull sites from ie Pantheon, Azure, github, jenkins, etc. More generally: plugins that let you get your apps/sites from somewhere and plugins that let you deploy your sites/apps other places.

### Kalabox object

The kbox object is the meat of any Kalabox plugin.

Here are some of the fun things you can use in your plugins and some basic examples. Each plugin has access to the [kbox object](http://api.kalabox.me/) which can allow you do stuff like this

1. Create new kbox commands (called tasks) and add additional functionality.
2. Hook into the event system and modify the runtime
3. Use the Kalabox engine to start/stop/create/destroy/inspect/etc containers.
4. Add steps to `kbox provision`
5. Manipulate your apps 
6. Add update steps to `kbox update`
7. Spin up new kinds of apps with `kbox create`
8. Integrate with new push/pull targets.

### Anatomy of a plugin

Example of a simple app plugin.

```js
// Dependencies get put into the function signature
module.exports = function(kbox) {

  // Super awesome plugin code

};
```
### Examples

#### Tasks

You can also register new tasks that do specific things. Registering tasks is fairly straightforward. Here is how we define a task to provision Kalabox.

```js
'use strict';

module.exports = function(kbox) {

  var util = require('./../util.js')(kbox);

  // Provision task.
  kbox.tasks.add(function(task) {
    task.path = ['provision'];
    task.description = 'Install or update kbox and it\'s dependencies.';
    task.func = util.createFrameworkFunc(task, kbox.install);
  });

};
```

#### Events

One of the more powerful parts of plugins is the ability to hook into various events that are emitted during the Kalabox runtime. Here is a list of some of the current events that you can hook into. We likely will add more in the future. Of course you can add your own events in your plugins as well :)

```js
// App events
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

#### Provision steps

You can add steps to the provisioner pretty easily as well. This is how we install the core services during provision

```js
module.exports = function(kbox) {

  var provisioned = kbox.core.deps.lookup('globalConfig').provisioned;

  var engineDep = (provisioned) ? 'engine-docker-prepared' : 'engine-up';
  kbox.install.registerStep(function(step) {
    step.name = 'services-kalabox-install';
    step.deps = [engineDep];
    step.description = 'Installing images for services...';
    step.all = function(state, done) {
      kbox.services.install(function(err) {
        if (err) {
          state.status = false;
          done(err);
        } else {
          done();
        }
      });
    };
  });
}
```

#### Task to list apps

```js
'use strict';

var _ = require('lodash');

module.exports = function(kbox) {
  // Display list of apps.
  kbox.tasks.add(function(task) {
    task.path = ['apps'];
    task.description = 'Display list of apps.';
    task.func = function(done) {
      kbox.app.list(function(err, apps) {
        if (err) {
          done(err);
        } else {
          var appNames = _.map(apps, function(app) {
            return app.name;
          });
          appNames.sort();
          _.forEach(appNames, function(appName) {
            console.log(appName);
          });
          done();
        }
      });
    };
  });
};
```

#### Task to stop app

```js
'use strict';

module.exports = function(kbox) {

  kbox.whenApp(function(app) {
    kbox.tasks.add(function(task) {
      task.path = [app.name, 'uninstall'];
      task.description = 'Uninstall an installed kbox application';
      task.func = function(done) {
        kbox.app.uninstall(app, done);
      };
    });
  });

};

```

#### REAL LIFE code examples

1. [Kalabox Docker Engine](https://github.com/kalabox/kalabox-engine-docker)
2. [Kalabox Core](https://github.com/kalabox/kalabox/tree/master/plugins)
3. [Kalabox Syncthing](https://github.com/kalabox/kalabox/tree/master/plugins)
4. [Kalabox Services](https://github.com/kalabox/kalabox-services-kalabox)
5. [Kalabox Drush](https://github.com/kalabox/kalabox-plugin-drush)
6. [Kalabox DB Env](https://github.com/kalabox/kalabox-plugin-dbenv)
7. [Kalabox Git](https://github.com/kalabox/kalabox-plugin-git)
8. [Kalabox Rysnc](https://github.com/kalabox/kalabox-plugin-rsync)
9. [Kalabox PHP](https://github.com/kalabox/kalabox-plugin-php)
10. [Kalabox Drupal App](https://github.com/kalabox/kalabox-app-drupal)
11. [Kalabox Backdrop App](https://github.com/kalabox/kalabox-app-backdrop)