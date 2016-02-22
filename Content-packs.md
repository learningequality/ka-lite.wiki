# Why content packs?

For 0.15 and below, we started packaging assessment exercise resources such as PNGs and images into their own zip file (called the assessment zip). These need to be installed before KA Lite is usable. We also had language packs -- files that are useful for different languages, such as subtitles, translation catalog files, and dubbed video mappings.

For 0.16, we decided to combine both language packs and the assessment zip into one pack, called the content pack. The reasons are:

- **performance**: previously, since translation and the topic tree bundling logic was separate, translation of the topic tree, as well as topic availability, has to be done on the fly. Now with the topic tree pre-translated, stored into database, and availability marked to an extent, the KA Lite server has to do less work, especially during startup.
- **non-english installer bundles**: with translation files bundled in with assessment resources, it will now be easier to create KA Lite installers with different languages bundled in.

# Terminology

- assessment resource zip: the zip file used for bundling assessment resources. Only contains assessment resources. This is the only zip file needed by KA Lite versions 0.15 and below to work.
- language packs: zip files containing language related resources. These include:
    - catalog files, for translating the interface and topic tree.
    - video subtitles
    - dubbed video mapping, to allow the admin to download videos dubbed in the language currently activated.
- topic tree JSON files: for 0.15 and below, the Khan Academy topic tree data has been stored in 3 different JSON files: `exercise.json`, `topics.json`, and `content.json`. These are read and translated during startup for all languages installed.

- `unpack_assessment_zip`: the management command used to extract the contents of the assessment resource zip, and place it in the right location to make it serveable by KA Lite.
- `languagepackdownload`: the management command used to extract the contents of a language pack, and place it in the right location. This makes them usable by Django and servable by KA Lite.

# Migrating from `unpack_assessment_zip` to `retrievecontentpack`
