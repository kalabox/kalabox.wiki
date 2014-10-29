SkyDNS and SkyDock are used on the docker bridge for containers
to resolve IP addresses by a structured name.

SkyDock watches Docker events and auto-generates DNS records based
on container names.

## Naming format

`<component>.<appname>.kbox`

For the `db` component of the `d7-app`, the hostname would be:

`db.d7-app.kbox`


## Environment Variables

Each container is launched with environment variables:
```
APPNAME
APPDOMAIN
```

`APPDOMAIN` is: `<appname>.kbox`. In the examples here, it would be `d7-app.kbox`.

Use this within your applications to programmatically set the hostname for a specific component.


## SkyDNS/SkyDock Detail

By default, SkyDock uses a format that doesn't work well with our needs,
but fortunately there's a plugin system which allows us to modify the
format.

The plugin below sets the following hostname format
```
<component key>.<appname>.kbox`
```

The Plugin: `/skydock.js` on the Docker host system:
```
function createService(container) {
    var arr = container.Config.Hostname.split('.');
    return {
        Port: 80,
        Environment: arr[1],
        TTL: defaultTTL,
        Service: arr[0],
        Instance: removeSlash(container.Name),
        Host: container.NetworkSettings.IpAddress
    };
}
```

The run command in `/etc/init.d/docker` needs the following arguments
added for DNS to automatically get assigned to the containers:
```
 --bip=172.17.42.1/16 --dns=172.17.42.1
```

SkyDNS and SkyDock are pulled and started like this:
```
docker pull crosbymichael/skydns
docker pull crosbymichael/skydock
docker run -d -p 172.17.42.1:53:53/udp --name skydns crosbymichael/skydns -nameserver 8.8.8.8:53 -domain kbox
docker run -d -v /var/run/docker.sock:/docker.sock -v /skydock.js:/skydock.js --name skydock crosbymichael/skydock -ttl 30  -environment dev -s /docker.sock -domain kbox -name skydns -plugins /skydock.js
```