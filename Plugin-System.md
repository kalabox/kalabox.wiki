Plugins can currently **register tasks** and **listen for events**.

Here is the hello world of plugins:
```
module.exports = function(plugin, manager, app) {
  // Register a task so you can run: kbox hello
  app.manager.registerTask('hello', function(){
    console.log('hello world');
    console.log('profile defined config for this plugin:', plugin);
  });

  // Listen for an app to start and print: hello <app title>
  app.on('post-start', function() {
    console.log('hello', 'app.config.title');
  });
};
```

## App Events

Events are based around the API tasks defined above. Events
are triggered before and after the task is complete.

There are 2 levels of events that an app object emits:
- App level: Before and after all containers have been processed.
- Component level: Before and after each container has been processed.

The following example demonstrates listening for `start`, at both
levels, before and after the containers are started.
```
app.on('pre-start', function() {
  console.log(app.name, 'is about to start');
});

app.on('post-start', function() {
  console.log(app.name, 'just completed starting');
});

app.on('pre-start-component, function(component) {
  console.log(component.cname, ' is about to start');
});

app.on('post-start-component, function(component) {
  console.log(component.cname, ' just finished starting');
});
```

Event list:
- build
- pull
- init
- start
- stop
- kill
- remove

`app_examples/d7-app/.kalabox/plugins` is a great reference for plugin examples.


## Emitting events

You can emit custom events if you have access to the `app` object like this:
```
app.emit('my-custom-event');

# or send some data with your event
app.emit('my-custom-event', data);
```

`lib/manager.js` and `lib/component.js` are good references for emitting events.