Unix (Mac OS X/Linux) installation
=============
Easy: 
* Download this [script](https://gist.github.com/aronasorman/f3c02b962daac446217b), then run `python setupkalite.py` in the same directory as the script.

Hard:
  0. Make sure you have `git` and `python` available in your system. Installation varies by distribution. Consult Google for that.
  1. Fork `learningequality/ka-lite`
  2. In your console, type in `git clone git@github.com:$USERNAME/ka-lite.git` where $USERNAME is your github username.
  3. Once the cloning is done, run `cd ka-lite`.
  4. Run `git checkout develop` to get you into the latest changes in KA Lite.
  5. Run `cd kalite`.
  6. Run `echo "DEBUG = True" > local_settings.py`
  7. Run `python manage.py setup --username=admin --password=pass --noinput`

  You should be all set and ready to go! To check, run `python manage.py kaserve`, wait for the output to stop scrolling, and then visit `127.0.0.1:8000` in your browser.
