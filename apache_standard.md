# apache standard structure

Each site is given a *shortname* which should be unique within your organization.  *Shortnames* are not the same as hostnames and it will be easier to keep track of them if you keep them distinct.

## top directories

* `/www` - where web static files and scripts are held
* `/var/log/httpd` - logs
* `/etc/httpd/conf.d` - configs
* `/etc/httpd/certs` - SSL certificates

## site static

For shortname *sample_short* these directories would exist within `/www/sample_short`:

* `cgi` for `/cgi` scripts
* `docroot` (new) or `html` (deprecated) for static files
* `docroot/img` for `/img` images
* `logs` for symlink to `/var/log/httpd/sample_short`
* `bin` (optional) for scripts
* `perllib` (optional) for perl modules

## other bits

* `/etc/httpd/conf.d/sample_short.conf` for VirtualHost configuration
* `/etc/httpd/certs/sample_short/` (optional) for SSL certificate for this site
* `/etc/fini/hostname.json` metadata for sites on *hostname*

## JSON metadata

Each site on a server should exist in `/etc/fini/hostname.json` where *hostname* is without the fully
qualified domain.  Each site will have a key of *short_name* pointing to subkeys of:

* `owner` - username (not UID) for who "owns" the site.  This user will have write permission to `/www/short_name/` and all subdirs and read permission to `/var/log/httpd/short_name/`.
* `group` - (optional) groupname
* `docroot` - should always be `/www/short_name/docroot`, but it saves refiguring that out, and allows for overrides.
* `webroot` - should always be `/www/short_name`, but it can be overridden
* `logdir` - should always be `/var/log/httpd/short_name/`, but it saves refiguring and allows for overrides.
* `certdir` - should always be `/etc/httpd/certs/short_name/`
* `configfile` - should always be `/etc/httpd/conf.d/short_name.conf`