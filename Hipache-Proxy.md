Hipache is used to proxy requests on the Docker Host (whether `1.3.3.7` for OSX or 127.0.0.1 for linux) to the appropriate container port on the Docker bridge.

A component may be defined as a proxy in the application config.
```
{
  "components": {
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

When a proxy is defined, Kalabox will create a record in hipache via redis
so that requests coming into the app domain on port 80 will be proxied to the
container ip/port of the `web` component.