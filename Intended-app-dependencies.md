The relationship between apps should be explicit and intentional.

**All** apps within the `kalite` directory are dependent on `settings.py` (at least until #1644 is complete).

#### Project-independent (and so won't be included in the list of dependencies):
* `fle-utils` - no dependencies. internal utilities for FLE. pretty much everything depends on it :)
* `fle-utils/chronograph` - no dependencies.
* `fle-utils/config` - no dependencies. Similar to `settings.py`, but written into the database.
* `securesync` - depends on `config` (to store the crypto keys) and `fle-utils`

#### Downloaded, tweaked, but don't have intra-app dependencies (outside of `settings.py`):
* `django_cherrypy_wsgiserver` - the main server process for the distributed server

#### New modules for KA Lite
* `distributed` - Depends on all apps that have distributed server end-points (`coachreports`, `control_panel`, `facility`, `main`, etc.)
* `coachreports` - Depends on `main` (for models)
* `control_panel` - Depends on `main` (for models) and `coachreports` (to integrate them into the interface)
* `facility` - depends on `config` (for default facility) and `securesync`
* `i18n` - depends on `config` (for default language), `main` (for mappings of youtube_id to video_id)
* `kalite` - The project; depends on all apps :)
* `khanload` - Depends on `main` (so it can write into main's data structures; could be refactored)
* `main` - depends on `facility` (for facility user logins).  SHOULD not have circular dependencies, but currently depends on `i18n` (to map youtube_ids to video_ids) and `khanload` (unnecessarily).
* `shared` - None / Not applicable
* `testing` - None / Not applicable
* `updates` - Depends on `main`... but could be refactored to become an independent library

#### Suggestions:
1. *(hard but important)* Remove all references of `i18n` from main (or vice verse), to avoid circular dependency.  Or, move relevant `i18n` code into `main`, as a fundamental circular dependency may indicate an arbitrary separation (in terms of apps)
2. *(not fun at all)* Try to separate `updates` into parts that are more independent / related to `chronograph`, and parts that are more related to `distributed`.
