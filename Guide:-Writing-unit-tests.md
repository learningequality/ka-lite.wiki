### Preliminaries
First, read up on Unit testing for Django. See this link [here](https://docs.djangoproject.com/en/1.4/topics/testing/). Note that this document is not a comprehensive overview of testing in Django, but is simply a walkthrough on how to begin writing tests for KA Lite with the project's bundled libraries. Check the given link for a more comprehensive overview of testing.


### Writing unit tests for already-existing functions
Unfortunately, the KA Lite project did not start with a strong testing culture. But hey, we're here to change that! 

#### Basic python functions
For this tutorial, let's start with a basic function in the `fle_utils` package:

Here's our function, found in `fle_utils/platforms.py`:
```python
def system_script_extension(system=None):
    """
    The extension for the one script that could be considered "the os script" for the given system..
    """
    exts = {
        "windows": ".bat",
        "darwin": ".command",
        "linux": ".sh",
    }
    system = system or platform.system()
    return exts.get(system.lower(), ".sh")


```
Simple to understand, simple to test. Let's get to it.

##### Testing the happy path a.k.a when everything works perfectly
To get ourselves motivated, let's first test "The Happy Path." This is when the user of this function uses it properly and gives the input our function needs to properly do its job. In this case, the happy path is pretty easy to see: our function can work with no input and should almost always return a proper response!


##### Preparing our file
Let's get to writing tests for it then. First off, make sure you have a clone of the `fle-utils` project on your local machine and that you are running Python 2.7. Then navigate to the `testing` directory and make sure you `testing/platforms_tests.py` exists with these lines in it:

```python
import os
import sys
import unittest

sys.path += [os.path.realpath('..')]

if __name__ == '__main__':
    unittest.main()
```

If it already exists and has these lines, then someone already followed this tutorial :) If so, for the sake of this tutorial, feel free to delete the contents of this file and insert those lines instead. Just remember NOT TO COMMIT IT AFTER. I REPEAT, DO NOT COMMIT IT, OR YOUR PULL REQUESTS WILL BE REJECTED TO THE HIGH HEAVENS.


