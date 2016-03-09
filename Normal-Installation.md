**These instructions apply to the KALABOX CLI ONLY.** Those interested in the Kalabox GUI should visit http://www.kalabox.io.

If you are not completely sure what to do with your shiny new `kbox` binary, here are some good pro tips to get started.

### 1. Download the correct binary

You will want to [go here](https://github.com/kalabox/kalabox/releases) and grab the latest binary for your operating system. 

**NOTE:** At this time we only *officially* support OSX 10.10+, Debian 7/Ubuntu 14.04+, and Windows 7+. We are adding support for other platforms but for now YMMV if you try to run Kalabox on another system.

### 2. Rename the binary

Locate the binary after it downloads. It should be named something like `kbox-win-amd64-v0.10.4-alpha4.exe` and generally will be in your `Downloads` folder. You will want to rename it.

```
kbox-win-amd64-v0.10.4-alpha4.exe -> kbox.exe
kbox-macosx-amd64-v0.10.4-alpha4 -> kbox
kbox-debian-amd64-v0.10.4-alpha4 -> kbox
```

### 3. Move the binary to a suitable $PATH directory. 

#### OSX/Debian

Generally `/usr/local/bin` will be where you want to move the binary however you can also open up a terminal and run `env`. Any directory listed in `PATH` will be suitable

```bash
env | grep PATH
PATH=/Users/mpirog/.rvm/gems/ruby-2.2.0/bin:/Users/mpirog/.rvm/gems/ruby-2.2.0@global/bin:/Users/mpirog/.rvm/rubies/ruby-2.2.0/bin:/usr/local/heroku/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/git/bin:/usr/local/mysql/bin:/Users/mpirog/.rvm/bin
GEM_PATH=/Users/mpirog/.rvm/gems/ruby-2.2.0:/Users/mpirog/.rvm/gems/ruby-2.2.0@global

# Using /usr/local/bin in this example
mv /path/to/downloaded/kbox /usr/local/bin/kbox
``` 

#### Windows

On Windows you will likely want to create a location to store your Kalabox binary. An obvious choice would be something like `~/kalabox`. Once you move your binary in there you will want to [add that location to your PATH variable](http://viralpatel.net/blogs/windows-7-set-environment-variable-without-admin-access/). 

```bash
move C:\path\to\downloads\kbox.exe C:\Users\pirog\kalabox\kbox.exe
```

Then adding `C:\Users\pirog\kalabox` to $PATH. 

### 4. Debian/OSX Only, make the binary executable

On Debian and OSX you need to make the binary executable. Go to where you moved the binary in Step 3. To use Kalabox for the current user only, run

```bash
sudo chmod +x kbox
```
or to make it available for all users on this computer, run
```bash
sudo chmod ug+x kbox
```

### 5. Engage

Open up a terminal or command prompt and run `kbox`. You should see something like this:

```
Usage: kbox <command> [-- <options>]

Global commands that can be run from anywhere
  config           Display the kbox configuration.
  create       
      pantheon     Creates a Pantheon app.
  env              Print Kalabox environmental vars.
  list             Display list of apps.
  update           Run this after you update your Kalabox code.
  version          Display the kbox version.

Options:
  -h, --help     Display help message.                                 [boolean]
  -v, --verbose  Use verbose output.                                   [boolean]
```