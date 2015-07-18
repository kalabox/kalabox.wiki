## Overview 

By default Kalabox can pull apps from and push apps to Pantheon... but this is much more than basic push/pull integration. Kalabox will build out a local Pantheon environment for each app. This means solr, redis, ssl and terminus all work just like they do on Pantheon. You can also use drush, wp-cli, ssl and more toggle php version. YAY!

## Creating and starting a Pantheon app

This will spin up a Pantheon-on-Kalabox environment, set up relevant tools like `terminus`, `drush` and `wp-cli` and pull down the site and environment that you choose. 

```bash
cd /dir/i/want/my/app/to/live (usually ~/kalabox/apps)
kbox create pantheon
? Pantheon dashboard email: mike@kalamuna.com
? Pantheon dashboard password: **********
? What do you want to do? Pull a pre-existing site from Pantheon
? Which site? greenbiz
? Which environment? gbz-870
? What will you call this monster you have created: greenbiz
? Php version? 5.3.29
? Git username? Mike Pirog
? Git email? mike@kalamuna.com
cd greenbiz
kbox start # Site is available at http(s)://greenbiz.kbox
```

## Tools and working with your code

You can run various Pantheon-helpful took like terminus.

```bash
Usage: kbox <command> [-- <options>]

Examples: 
  kbox drush -- --drush-version=5
  kbox terminus -- --h
  kbox wp
  kbox git
  kbox rsync

Commands:
  drush           Run drush commands.
  git             Run git commands.
  rsync           Run rsync commands.
  terminus        Run terminus commands.
  wp              Run wp-cli commands.

```

## Pulling from Pantheon

## Pushing to Pantheon

## SSL

## SOLR

## Redis

## Xdebug

xdebug is set up on your php appserver. Here is an example SublimeText 2 config (similar settings have been tested on Codebug, Eclipse, and other debugging tools). Note that you may need to launch it in the browser the first time using XDEBUG_SESSION_START=1 as a query parameter (ex: http://my-app.kbox/some-page?XDEBUG_SESSION_START=1). If breakpoints aren't working in your debugger, try inserting xdebug_break() in your code.

```json
{
  "folders":
  [
    {
      "path": "/local/path/to/my/code"
    }
  ],
  "settings":
  {
    "xdebug":
    {
      "max_children": 32,
      "max_depth": 16,
      "pretty_output": true,
      "path_mapping":
      {
        "/code/": "/local/path/to/my/code/"
      },
      "port": 9000,
      "url": "http://mysite.kbox/"
    }
  }
}
```