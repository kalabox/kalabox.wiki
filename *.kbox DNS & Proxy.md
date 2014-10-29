Hipache is used to proxy requests on the Docker Host (whether `1.3.3.7` for OSX or `127.0.0.1` for linux) to the appropriate container port on the Docker bridge.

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


## Wildcard *.kbox DNS

We may be able to use `skydns` eventually, but for now, `dnsmasq` is used for
the user's local system to resolve .kbox addresses to the proxy service.

There is a dnsmasq docker build in the `dockerfiles` directory that is setup
with a wildcard configuration to direct `*.kbox` to `1.3.3.7`

Use this to build and run the service
```
cd dockerfiles/kalabox/dnsmasq
docker build -t kalabox/dnsmasq .
docker run -d --name dns -p 1.3.3.7:53:53 kalabox/dnsmasq
```

The last step is to configure the user's host to use 1.3.3.7 for DNS.

OSX:
```
sudo echo 'nameserver 1.3.3.7' > /etc/resolver/kbox
```

Linux:
```
sudo echo 'nameserver 127.0.0.1' >> /etc/resolv.cnf
```

Windows:
```
???
```