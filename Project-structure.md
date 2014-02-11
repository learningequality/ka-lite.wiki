KA Lite is a medium-size project, so keeping a well-defined structure is essential to making it understandable.

Below is an outline of the directory structure for the project, as well as how apps are currently structured.


## Directories
The KA Lite project has the following subdirectories:

### Code
* [kalite](https://github.com/learningequality/ka-lite/tree/master/kalite) - Django apps we've created or downloaded and modified for the ka lite projects
* [python-packages](https://github.com/learningequality/ka-lite/tree/master/python-packages) - Django apps and Python package dependencies for apps within `kalite`
* [scripts](https://github.com/learningequality/ka-lite/tree/master/scripts) - OS-specific scripts for starting/stopping server (and other similar tasks)

### Resources
* [content](https://github.com/learningequality/ka-lite/tree/master/content) - contains video files and video preview images
* [data](https://github.com/learningequality/ka-lite/tree/develop/data) - private json data files the server uses
* [docs](https://github.com/learningequality/ka-lite/tree/master/docs) - .md files for developers and KA Lite users
* [locale](https://github.com/learningequality/ka-lite/tree/master/locale) - contains translations that are downloaded via language pack updates

## App structure

### Files
* Each app contains relevant standard Django files (`forms.py`, `models.py`, `views.py`, `urls.py`)
* Some apps have both HTML views as well as API/JSON views.  These are defined by `api_xxx.py` files, such as `api_views.py`, `api_urls.py`, etc.
* Any shared functions across the app/module with other apps should be defined within the `__init__.py` file
* Some apps have additional functionality, especially for central server - distributed server interactions (e.g. `api_client.py`).  This may get refactored...
