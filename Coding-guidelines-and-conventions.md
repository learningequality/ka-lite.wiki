Guidelines
===

### Priority on efficiency

KA Lite is designed to function reasonably well on low power devices (such as a Raspberry Pi), meaning we want to avoid doing anything computationally intensive. Also, for the cross-device syncing operations, connection bandwidth and speed are often expensive and slow, so we should always try to minimize the amount of data needing to be transferred.

### Avoiding non-python dependencies

Because we want an extremely low friction cross-platform installation process, we only want to depend on Python libraries that are pure Python (no compiled C modules, etc) and cross-platform (i.e., work on both Linux, OSX and Windows). This allows us to fully include any dependencies directly in the codebase, to simplify download and installation.

Soft dependencies on a package with binaries is fine; e.g., for efficiency reasons, the project takes advantage of `python-m2crypto` if available, but falls back to `python-rsa` (a pure Python implementation) otherwise.

### Python 2.6 restrictions

KA Lite lists Python 2.6 or 2.7 as a dependency, and thus any code written needs to be backwards compatible with Python 2.6, meaning:

1. Do not use dictionary comprehensions (e.g. `{num, num**2 for num in range(100)}`).
2. Do not use the `OrderedDict` data structure.
3. Do not use the `argparse` module.
4. Do not use the `viewkeys()`, `viewvalues()`, and `viewitems()` methods of the dict class.
5. Do not define set literals using braces (e.g. `{4,5,6,7}`). Instead, use the set constructor (e.g. `set([4,5,6,7])`).

### i18n-everything

Internationalization is core to our project and is sprinkled throughout the code, in terms of features we've created and exposing strings to users.

In order to expose strings to users, please follow the following conventions:
* In `.py` files (python code), 
    * Make sure to import `ugettext` (`from django.utils.translation import ugettext as _`)
    * Wrap any user-facing string with `_("String")`, with 
* In `.html` files (Django template files)
    * Make sure to import `i18n` (`{% load i18n %}' on the second line of the template)
    * Wrap any user-facing string with `{% trans 'String' %}` or `{% blocktrans %}String{% endblocktrans %}`
* In `.js` files (JavaScript files)
    * Wrap any user-facing string with `gettext("String")`




### Style guides

For code, we generally follow the [PEP8 conventions](http://www.python.org/dev/peps/pep-0008/), with a few exceptions/clarifications:

* Limit line length to 119 characters (PEP8 limits lines to 79 characters, but this can lead to a lot of wrapping)
* We're somewhat flexible in where we put empty lines; the goal is to use empty lines as punctuation to separate semantic units.

For comments, we follow [Google's Python Style Guide](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html?showone=Comments#Comments), which contain docstring formatting instructions.

* Read more about expectations related to [documentation and testing](Submitting Pull Requests#Documentation and Testing).


### Naming conventions

Besides styles, variable names should be kept consistent.

Paths
* variables/functions for directory paths: `my_varname_dirpath`
* variables/functions for file paths: `my_varname_filepath`

File pointers:
* `with open('fil.txt') as fp:"`


### CSS: overriding Khan Academy's styling.

The file `khan-site.css` is from khan-exercises, and we don't want to modify it, in case we want to update it from there in the future. Instead, most CSS styling goes in khan-lite.css, and will override any styles defined in `khan-site.css`. 

For styles that will only ever be used on a single page, they can be defined in a `<style>` block inside `{% block headcss %}`. Avoid using inline (tag attribute) styles at all costs.
