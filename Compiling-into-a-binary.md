As the Kalabox ecosystem grows you might want to mix and match your own backends, plugins and apps and then compile a custom binary for easy distribution. There is a nifty grunt task to do this for you.

*You currently cannot cross compile so you will have to do this on each platform you desire.*

## Dependencies

Generally you just need:

1. [Node 4.2](https://nodejs.org/en/download/)
2. [JXCore 3.x](http://jxcore.com/downloads/)
3. Kalabox source

Check out our scripts over here https://github.com/kalabox/kalabox-ted/tree/master/scripts/build if you want additional clarity

## Instructions

```bash
cd /kalabox/source/directory
grunt build
cd dist
```

Binary should live in `dist` directory. 