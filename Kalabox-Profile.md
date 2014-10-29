A `profile` is a `.kalabox` directory at the root of a project which contains a `profile.json` file which defines the app, and any additional configuration, plugins, persistent data, or anything else the profile designer defines.

When a kalabox app is started, the base directory where `.kalabox` exists is mounted to the `/src` path of each container. That makes profile directory is accessible within the context of a container at `/src/.kalabox`.

The `.kalabox/profile.json` file defines the app title, name, plugin dependencies, and components. Let's take a look at the example app for Drupal 7 defined below.

```
{
  "title": "Drupal 7 App",
  "name": "d7-app",
  "profile": "kalabox-profile-drupal7",
  "plugins": {
    "kalabox-plugin-drupal7": {},
    "kalabox-plugin-drush": {}
  },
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
    },
    "web": {
      "image": {
        "name": "kalabox/nginx",
        "build": true,
        "src": "dockerfiles/kalabox/nginx"
      },
      "proxy": [
        {
          "port": "80/tcp",
          "default": true
        }
      ]
    }
  }
}
```

**title:** The human readable application title.

**name:** Lower case alphanumeric characters and hyphens are allowed as an application name.

**plugins:** An object keyed by plugin path, with plugin configurations in each object. (if required)

**components:** An object keyed by component id, with the contents containing meta data about the Docker image used to implement itself.


For each component, when `build` is set to `true`, the module will look for the `src` in the following order:
- Relative to the .kalabox/dockerfiles
- In the ~/.kalabox directory
- In the App manager source directory

When `build` is false, or not present, the module will attempt to pull the image via `docker pull`.