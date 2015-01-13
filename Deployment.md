# Deployment

This wiki section concerns various methods of deploying KA Lite using HTTP servers and application servers different from the bundled CherryPy.

KA Lite includes a web server implemented in pure Python for serving the website (see the [main installation docs for instructions](https://github.com/learningequality/ka-lite/blob/master/INSTALL.md) on getting it set up), capable of handling hundreds of simultaneous users while using very little memory. It is therefore not necessary to deploy KA Lite as a normal Django project, unless you have very specific needs.

## Nginx + UWSGI

benjaoming: TODO

## Apache

You will need to install:
* [Apache server](http://httpd.apache.org/) 2.0 or greater (1.3 may also work, but is not tested)
* The [mod_wsgi](http://code.google.com/p/modwsgi/) module for Apache

To get the recommended virtual host settings, run `python manage.py apacheconfig` and copy the output into your Apache config.

### Linux

Most versions of Linux should have Apache available for installation through their package management systems. In Ubuntu/Debian, you should be able to install Apache and mod_wsgi via:

`sudo apt-get install apache2 libapache2-mod-wsgi`

Otherwise, view instructions and installation packages [for other Linux distributions](http://code.google.com/p/modwsgi/wiki/InstallationOnLinux).

### Windows

Install and configure Apache 2.0, 2.2, or 2.4 by following the instructions [here](http://httpd.apache.org/docs/2.2/platform/windows.html).

To add the mod_wsgi plugin to Apache, download the appropriate mod_wsgi file from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#mod_wsgi), and copy the file to your Apache modules folder as described [here](http://code.google.com/p/modwsgi/wiki/InstallationOnWindows).

Finally, add this line to httpd.conf file: `LoadModule wsgi_module modules/mod_wsgi.so`
