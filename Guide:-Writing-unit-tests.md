
### Preliminaries
First, read up on Unit testing for Django. See this link [here](https://docs.djangoproject.com/en/1.4/topics/testing/). Note that this document is not a comprehensive overview of testing in Django, but is simply a walkthrough on how to begin writing tests for KA Lite with the project's bundled libraries. Check the given link for a more comprehensive overview of testing.


### Writing unit tests for already-existing functions
Unfortunately, the KA Lite project did not start with a strong testing culture. But hey, we're here to change that! 

#### Basic functions
For this tutorial, let's start with a basic function in the `fle_utils` package:

Here's our function, found in `fle_utils/general.py`:
```python
def ensure_dir(path):
    """Create the entire directory path, if it doesn't exist already."""
    try:
        os.makedirs(path)
    except OSError, e:
        if e.errno == errno.EEXIST:
            # file already exists
            if not os.path.isdir(path):
                # file exists but is not a directory
                raise OSError(errno.ENOTDIR, "Not a directory: '%s'" % path)
            pass  # directory already exists
        else:
            raise

```