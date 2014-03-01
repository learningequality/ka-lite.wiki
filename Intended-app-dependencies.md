The relationship between apps should be explicit and intentional.

**All** apps within the `kalite` directory are dependent on `settings.py` (at least until #1644 is complete).

The following apps were downloaded, and don't have intra-app dependencies (outside of `settings`):
* `django_cherrypy_wsgiserver` - the main server process for the distributed server
* `faq` - used on the central server for our FAQ page
* `registration` - used on the central server for user registration / activation / password reset.

The following apps to be project-independent soon, and so won't be included in the list of dependencies:
* `chronograph` - no dependencies.
* `config` - no dependencies. Similar to `settings.py`, but written into the database.
* `fle-utils` - no dependencies. internal utilities for FLE. pretty much everything depends on it :)
* `securesync` - depends on `config` (to store the crypto keys) and `fle-utils`

Shared across distributed and central server:
* `coachreports` - Depends on `main` (for models)
* `control_panel` - Depends on `main` (for models) and `coachreports` (to integrate them into the interface)
* `facility` - depends on `config` (for default facility) and `securesync`
* `i18n` - depends on `config` (for default language), `main` (for mappings of youtube_id to video_id)
* `main` - depends on `facility` (for facility user logins).  SHOULD not have circular dependencies, but currently depends on: `i18n` (to map youtube_ids to video_ids), `khanload`, and anybody else that exposes urls (`control_panel`).
* `shared` - None / Not applicable
* `testing` - None / Not applicable

Distributed server:
* `kalite` - Depends on all apps :)
* `khanload` - Depends on `main` (so it can write into main's data structures; could be refactored)
* `updates` - Depends on `main`... but could be refactored to become an independent library

Central server:
* `central` - depends on `main`, `khanload` (for downloading KA data), `i18n` (for language pack creation and downloads), `control_panel`, `coachreports`, `facility`, .... etc.
* `contact` - no dependencies
* `stats` - depends on `main`, `i18n`

Suggestion:
* Separate `distributed` server website from `main` data app and data manipulation tools, to reduce the # of circular dependencies.
