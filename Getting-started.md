Firstly, thank you for your interest in contributing to KA Lite! The project was founded by volunteers dedicated to helping make educational materials more accessible to those in need, and every contribution makes a difference. 

Feel free to follow the instructions below to start playing with the codebase.  When you're ready, take a look at the [GitHub issues page](https://github.com/learningequality/ka-lite/issues) (filter by milestone, based on [current deliverables](https://github.com/learningequality/ka-lite/wiki#deliverables)) and jump right in, or contact us ([email](mailto:dev@learningequality.org) or [hipchat](https://www.hipchat.com/gep6eeoD7)) for more details about our latest priorities.

### Setting up KA Lite for development

First of all, make sure you've forked the main KA Lite repository ([sign up and configure a GitHub account](https://help.github.com/categories/54/articles) first, if needed).

There are a couple of ways  to put a local copy of your fork into your local machine for development:

#### Unix (Mac OS X/Linux) installation

##### Easy: 
* Download this [script](https://gist.github.com/aronasorman/f3c02b962daac446217b), then run `python setupkalite.py` in the same directory as the script.

##### Hard:
  0. Make sure you have `git` and `python` available in your system. Installation varies by distribution. Consult Google for that.
  1. Fork `learningequality/ka-lite`
  2. In your console, type in `git clone git@github.com:$USERNAME/ka-lite.git` where $USERNAME is your github username.
  3. Once the cloning is done, run `cd ka-lite`.
  4. Add the upstream remote so you can pull in the most recent changes: `git remote add upstream git@github.com:learningequality/ka-lite.git`
  5. Run `git checkout develop` to get you into the latest changes in KA Lite.
  6. Run `cd kalite`.
  7. Run `echo "DEBUG = True" > local_settings.py`
  8. Run `python manage.py setup --username=admin --password=pass --noinput`

You should be all set and ready to go! To check, run `python manage.py kaserve`, wait for the output to stop scrolling, and then visit `127.0.0.1:8000` in your browser.

**Check out our [style guide](Coding guidelines and conventions) for tips on making changes and our [instructions for submitting pull requests](Submitting pull requests) to get your changes included in the main the project!**

Now that you have KA Lite up and running, take a look at the [GitHub issues page](https://github.com/learningequality/ka-lite/issues) and jump right in, or contact us ([email](mailto:dev@learningequality.org) or [hipchat](https://www.hipchat.com/gep6eeoD7)) for more details about our latest priorities.