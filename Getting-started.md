Firstly, thank you for your interest in contributing to KA Lite! The project was founded by volunteers dedicated to helping make educational materials more accessible to those in need, and every contribution makes a difference. The instructions below should get you up and running with the code in no time! 

### Setting up KA Lite for development

First of all, make sure you've forked the main KA Lite repository ([sign up and configure a GitHub account](https://help.github.com/categories/54/articles) first, if needed).

If you would like to learn more about using Git, try this [tutorial](https://pcottle.github.io/learnGitBranching/)!

Before proceeding, make sure you [register your SSH keys on GitHub](https://help.github.com/articles/generating-ssh-keys/).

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
  6. To ensure you have the required packages:
     - [install pip](https://pypi.python.org/pypi/pip) if you don't have it already.
     - Install the dependencies listed in requirements.txt: `pip install -r requirements.txt`
  6. Run `cd kalite`.
  7. Run `echo "DEBUG = True" > local_settings.py`
  8. Run `python manage.py setup --username=admin --password=pass --noinput`

You should be all set and ready to go! To check, run `python manage.py kaserve`, wait for the output to stop scrolling, and then visit `127.0.0.1:8008` in your browser.

### Getting your changes back into KA Lite

See the guide to [opening pull requests](https://github.com/learningequality/ka-lite/wiki/Submitting-Pull-Requests).