Caching is a way for the web server to be more efficient in its responses, by serving stored results computed while serving a previous request, rather than recomputing it.  The major challenge with caching is: when do you invalidate your cache items (and force the server to recompute the result)?

KA Lite caches in two different ways:
* per thread: For each server thread, listening for HTTP requests, keep some data in memory.
* global: Store server responses and data to disk, or to the database.

For each, we cache different information:
* per thread
    * Topic tree
* global
    * Content pages: Homepage, topic pages, video pages, exercise pages
    * Search: topic tree sent to the client

Below, I outline how we implement caching (and cache invalidation) for each of the above pages.

## Caching topic tree data

Topic tree data is stored in memory, so that any page requiring Khan Academy metadata can be generated quickly.  We also store details about the # of videos available, what their URLs are, and more!

The topic tree is loaded in `shared/topic_tools.py:get_topic_tree`.  Additional properties are stamped on from the `main` app calling into `shared/videos.py:stamp_availability_on_topic` and `stamp_availability_on_video`.

### Cache invalidation

In this case, cache invalidation is difficult.  We have no direct signaling method across threads, so we must post some global message, then the thread must be smart enough to read that message and act accordingly.

Thus far, we have the following invalidation events and strategies:
* **reloading video content** - 