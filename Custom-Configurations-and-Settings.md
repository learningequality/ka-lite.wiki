# Customizing the configuration
Once you have deployed KA Lite to a computer, there are a number of ways you can customize the behavior of your installation. Below, you will find a list of these possible customizations with instructions or descriptions on how to implement them.  

Please follow these instructions carefully! Customizing the server incorrectly can break your installation. It can be very hard to find and undo the error and you do so _at your own risk!_

## List of settings:
In order to use these custom settings, you must add a file called "local_settings.py" in the same folder that you find the file "settings.py" (ka-lite/kalite/settings.py). Below is a list of options that you can set in `local_settings.py`, and what they mean.

Available as of v0.11.1

* `CONTENT_ROOT = "<path to desired content folder>"` (default=ka-lite/content) This is the path that KA Lite will use to look for KA Lite video files to play.  Change the path to another local directory to get video files from that directory.
* `TIME_ZONE = <desired time zone>`  (default = "America/Los_Angeles") You can set this to be the local time zone for your installation. Choices can be found [here](http://en.wikipedia.org/wiki/List_of_tz_zones_by_name).
* `LANGUAGE_CODE = "<desired ISO 639-1 Language Code>"` (default = "en-us") You can set this to the desired language code for this installation (All choices can be found [here](http://www.i18nguy.com/unicode/language-identifiers.html)).  If there are translations available, our web server will show them in KA Lite. Soon, we hope to provide support for internationalized content inside the KA Lite interface. 
* `USE_I18N = <True or False>` (default = True) If you set this to False, our web server will make some optimizations so as to avoid loading internationalization tools. Things might run a little faster, but you won't have support for translated content.
* `USE_L10N = True` By default, this is set to False. If you set this to True, Django will format dates, numbers and calendars according to the current locale. For example, January 5, 2000 would be 1/5/2000 if locale = "en-us" and 5/1/2000 if locale = "en-gb"
* PRODUCTION_PORT = <desired port number> (default=8008)` This is the port that KA Lite will run on when started. [Here is a list of available ports](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers).  
* `USER_LOG_MAX_RECORDS = <desired maxium for user log records>` (default = 0) When this is set to any non-zero number, we will record (and sync for online tracking) user login activity, summarized for every month (which is configurable, see below).  Default is set to 0, for efficiency purposes--but if you want to record this, setting to 1 is enough!  The # of records kept are not "summary" records, but raw records of every login.  These "raw" data are not synced, but are kept on your local machine only--there's too many of them. 
* `USER_LOG_SUMMARY_FREQUENCY = <desired frequency in the following format (number, amount of time)>` (default = (1, "months") This determines the granularity of how we summarize and store user log data.  One database row is kept for each student, on each KA Lite installation, for the defined time period.  Acceptable values are: 
   * (1, "months"), (2, "months"), (3, "months"), (6, "months") - separate logged data for every month, 2 months, 3 months, or 6 months, respectively
   * (1, "weeks") - separate logged data for every week ** NOTE THIS MAY PRODUCE A LOT OF DATA **
* `SYNC_SESSIONS_MAX_RECORDS = <desired max records of sync sessions>` (default = 10) Every time your installation syncs data, we record the time of the sync, the # of successful logs that were uploaded and downloaded, and any failures. This setting is how many such records we keep on your local server, for display. When you log in to our online server, you will see a *full* history of these records.
* `CRONSERVER_FREQUENCY = <desired frequency of cronserver to run in seconds>` (default = 10 minutes) This is how frequently KA Lite tries to synchronize user data with other Devices on your Zone.  This can be changed to sync data more often (use a smaller #), or if you're never online (can be set to a large number)
* `CACHE_TIME = <desired length of cache time, in seconds>` (default = 5*365*24*60*60) (that's 5 years!) Our basic topic pages, video pages, and exercise pages rarely change--only when you download new videos (changes made by user logins are made in a different way).  Therefore, we can "cache" copies of these pages, to avoid constantly regenerating them, and speed up KA Lite.  We have logic to delete the cached copies, and therefore generate new copies, if you download new videos or delete old videos through our interface.  
If you would like to disable caching, set `CACHE_TIME = 0`. 
* `CACHE_LOCATION = '<path to cache directory>'` (default= dir named kalite_web_cache in the OS temporary dir) Some operating systems will clear the temporary directories when the system is rebooted.  To retain the cache between reboots, an alternative location can be specified.  (for example on Linix, "/var/tmp/kalite_web_cache")
* `CHERRYPY_THREAD_COUNT = <number of threads>` (default=50) The CherryPy Webserver can handle multiple page requests simultaneously.  The default is 50, but for slow or single CPU servers, performance will be improved if the number of threads is reduced.  Minimum number of threads is 10, optimum setting for Raspberry Pi is 18.
* `USE_MPLAYER = <True or False>` (default = False) With this setting, if the browser is run from the same computer as the KA Lite server, then instead of playing the video in the browser, the video will be launched outside of the browser and played in mplayer - a light-weight video player that is included with the KA Lite software. This is intended for use only on the Raspberry Pi, where no other video player is available.
* `LOCKDOWN = <True or False>` (default = False) This settings prevents users from watching videos or doing exercises without being logged into an account.
* `CONFIG_PACKAGE = "UserRestricted"` This setting prevents users from Signing Up, forcing student accounts to be added by the admin. 

If you examine settings.py you will frequently see variables set with the following syntax:

`DEBUG = getattr(local_settings, "DEBUG", False)`

This is essentially checking first to see if DEBUG is set in local_settings. If it is, use that, if not, set it to False. Any variable set with this syntax in settings.py can be overwritten in local_settings.py. Again, don't change anything on a live installation that you aren't sure about, but for testing purposes, feel free to experiment!