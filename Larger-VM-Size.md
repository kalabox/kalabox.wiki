### For the Kalabox Docker Engine only

If you need more then the default 20 GBs VM disk size, then you can pass in the `-d` or `--disksize` flag into `kbox provision`. You can only do this on the initial `kbox provision`.

See `kbox provision -- -h`

```
Options:
  -h, --help      Display help message.                                [boolean]
  -v, --verbose   Use verbose output.                                  [boolean]
  -t, --test      Display list of steps instead of running steps.      [boolean]
  -d, --disksize  Change the default disk size, in MB units.            [string]
```

This is how you would increase your VM size to ~50GB

```
kbox provision -- -d=50000
```


