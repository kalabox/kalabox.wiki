Most kalabox apps worth their salt will make sure of shared config so users can change basic settings of common services without having to rebuild their entire container.

For example you will also see a `config` folder in the root of the backdrop app. This allows you to easily change the settings of your services. For example, go into `config/php/php.ini` and change the `memory_limit` to something else. Then a simple `kbox backdrop stop` and `kbox backdrop start` and your new settings are there!

Beware though as not all apps have this feature! Consult the dockerfiles (which may be on the Docker registry) for each app to see how you can share your config like this.