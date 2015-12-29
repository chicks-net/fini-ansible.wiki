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
