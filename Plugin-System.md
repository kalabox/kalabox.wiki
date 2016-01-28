Kalabox also comes with a plugin system which allows for users to add additional contrib functionality from npm or to write their own global or app specific plugins. Kalabox drinks its own plugin system to implement basically everything so you can check out the plugins folder for some examples. With plugins you can do these kinds of things AND SO MUCH MORE!!!

1. Hook into the event runtime to change config or do additional things
2. Add additional commands to kalabox
3. Install additional dependencies
4. Integrate with hosting providers
5. Pull down random cat gifs

While there is no programmatic distinction between plugins, there are two special kinds of plugins that exit.

#### Engines backends

These power the Kalabox container engine and implement its engine interface.

#### Apps

These are start states for specific kinds of apps such as [Pantheon](https://github.com/kalabox/kalabox-app-pantheon)

You could make start states for the following things

* Kalamuna
* Laravel
* Ruby
* FrontPage 97

### The Kalabox object

The kbox object is the meat of any Kalabox plugin.

Here are some of the fun things you can use in your plugins and some basic examples. Each plugin has access to the [kbox object](http://api.kalabox.me/) which can allow you do stuff like this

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

And a great events example that prints a Gilbert and Sullivan lyric to console after every app is started.

```js
'use strict';

module.exports = function(kbox) {

  kbox.core.events.on('post-app-start', function(app) {
    console.log('A BRITISH TAR IS A SOARING SOUL!')
  });

}
```

#### Install steps

You can add steps to the install pretty easily as well. This is how we install some services during install

```js
module.exports = function(kbox) {

  /*
   * Submit core images for install
   */
  if (util.needsImages()) {
    kbox.install.registerStep(function(step) {
      step.name = 'services-kalabox-install';
      step.subscribes = ['core-image-build'];
      step.description = 'Adding services images to build list...';
      step.all = function(state) {
        state.images.push(serviceImages);
      };

    });
  }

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
