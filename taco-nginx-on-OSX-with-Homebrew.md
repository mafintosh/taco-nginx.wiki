_The instructions in this page are likely to become stale as the related software evolves. The instructions are based on taco-nginx v1.9.0 and nginx version: nginx/1.8.0_

If you want to use taco-nginx on Mac OSX, you've got to do a little bit of extra work.  These instructions only apply if you're using [homebrew](http://brew.sh/) to install nginx.  

## Install nginx using homebrew

If you have not already installed nginx, do it by calling

    $ brew install nginx

This gives you a working version of nginx that you can run by calling `nginx` on the command line.

taco-nginx makes a few assumptions that don't match with homebrew's default setup of nginx:

1. taco-nginx writes .conf files into the `/etc/nginx/conf.d` directory
2. taco-nginx uses port 80 and port 443 as the HTTP and HTTPS ports

The following steps explain how to make the two compatible.

## Set up conf.d and make nginx watch it

First, create the `/etc/nginx/conf.d` directory. If you don't do that, taco-nginx will fail when it tries to write its .conf files into that directory.

    $ mkdir -p /etc/nginx/conf.d

Then tell nginx to load any .conf files from `/etc/nginx/conf.d`.  To do this, open your `/usr/local/etc/nginx/nginx.conf` in a text editor and add the line `include /etc/nginx/conf.d/*.conf;` at the end of the http section. taco-nginx assumes that its conf files will be loaded in the http scope, not the nginx root scope, so it's important to put this line inside of the curly braces that begin `http {`.  Here's an example:

```
http {
    ...

    server {
        listen  8080;
        ...

    }

    # This is the line you want to add
    include /etc/nginx/conf.d/*.conf;
}
include servers/*;
```

Now you have nginx set up to recognize the .conf files that taco-nginx generates, but you also need to deal with the HTTP and HTTPS ports.

## HTTP and HTTPS Ports

taco-nginx assumes that you're running nginx on ports 80 and 443. Homebrew makes nginx run on port 8080 instead.  This is because on OSX nginx will only be able to bind to ports less than 1024 (aka _privileged_ ports) if you run nginx as root.

**Option 1**: tell taco-nginx to use different ports

The easiest solution is to tell taco-nginx which ports to use.

    $ taco-nginx --name my-service --http-port 8080 --https-port 8443 node server.js


**Option 2**: run nginx as root

If you want to bind to ports 80 and 443, you will need to run nginx as root and then modify your nginx.conf to use those ports instead of port 8080. For info on how to do this, see reference materials like [How to start nginx on port 80 at Mac OSX boot up / log in](http://derickbailey.com/2014/12/27/how-to-start-nginx-on-port-80-at-mac-osx-boot-up-log-in/)

