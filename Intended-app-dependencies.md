The relationship between apps should be explicit and intentional.

**All** apps within the `kalite` directory are dependent on `settings.py` (at least until #1644 is complete).

#### Downloaded, tweaked, but don't have intra-app dependencies (outside of `settings.py`):
* `django_cherrypy_wsgiserver` - the main server process for the distributed server
* `faq` - used on the central server for our FAQ page
* `registration` - used on the central server for user registration / activation / password reset.

#### Soon-to-be project-independent (and so won't be included in the list of dependencies):
* `chronograph` - no dependencies.
* `config` - no dependencies. Similar to `settings.py`, but written into the database.
* `fle-utils` - (now project-independent!) no dependencies. internal utilities for FLE. pretty much everything depends on it :)
* `securesync` - depends on `config` (to store the crypto keys) and `fle-utils`

#### Shared across distributed and central server:
* `coachreports` - Depends on `main` (for models)
* `control_panel` - Depends on `main` (for models) and `coachreports` (to integrate them into the interface)
* `facility` - depends on `config` (for default facility) and `securesync`
* `i18n` - depends on `config` (for default language), `main` (for mappings of youtube_id to video_id)
* `kalite` - The project; depends on all apps :)
* `main` - depends on `facility` (for facility user logins).  SHOULD not have circular dependencies, but currently depends on `i18n` (to map youtube_ids to video_ids) and `khanload` (unnecessarily).
* `shared` - None / Not applicable
* `testing` - None / Not applicable

#### Distributed server:
* `distributed` - Depends on all apps that have distributed server end-points (`coachreports`, `control_panel`, `facility`, `main`, etc.)
* `khanload` - Depends on `main` (so it can write into main's data structures; could be refactored)
* `updates` - Depends on `main`... but could be refactored to become an independent library

#### Central server:
* `central` - depends on `main`, `khanload` (for downloading KA data), `i18n` (for language pack creation and downloads), `control_panel`, `coachreports`, `facility`, .... etc.
* `contact` - no dependencies
* `stats` - depends on `main`, `i18n`

#### Suggestion:
1. **DONE** Remove all references of `khanload` from `main` - `khanload` needs main, but not the other way around.
2. *(hard but important)* Remove all references of `i18n` from main (or vice verse), to avoid circular dependency.  Or, move relevant `i18n` code into `main`, as a fundamental circular dependency may indicate an arbitrary separation (in terms of apps)
3. **DONE** Separate `distributed` server website from `main` data app and data manipulation tools, to reduce the # of circular dependencies and make a clearer inter-app API for the data manipulations within `main`
4. *(not fun at all)* Try to separate `updates` into parts that are more independent / related to `chronograph`, and parts that are more related to `distributed`.
