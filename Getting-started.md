Firstly, thank you for your interest in contributing to KA Lite! The project was founded by volunteers dedicated to helping make educational materials more accessible to those in need, and every contribution makes a difference. 

Feel free to follow the instructions below to start playing with the codebase.  When you're ready, take a look at the [GitHub issues page](https://github.com/learningequality/ka-lite/issues) (filter by milestone, based on [current deliverables](https://github.com/learningequality/ka-lite/wiki#deliverables)) and jump right in, or   contact us ([email](mailto:dev@learningequality.org) or [hipchat](https://www.hipchat.com/gep6eeoD7)) for more details about our latest priorities.

### Setting up KA Lite for development

1. Fork the main KA Lite repository ([sign up and configure a GitHub account](https://help.github.com/categories/54/articles) first, if needed).
2. Clone your own repository (the one you forked), e.g., if you're using SSH authentication, it would be:
```git clone git@github.com:YOURACCOUNTNAME/ka-lite.git``` (you can copy this url from your repository page)
3. After cloning, switch to the `develop` branch, which is where any commits you make should go (unless you want to make a feature branch): 
```git checkout develop``` (we are roughly following the [successful git branching model](http://nvie.com/posts/a-successful-git-branching-model/) conventions)
4. In the `ka-lite/kalite` directory, add a file called `local_settings.py`, and add the line `DEBUG = True` to it.
5. In the `ka-lite` directory, run the `setup_linux.sh` (Linux) `setup_mac.command` (OSX), or `setup_windows.bat` (Windows!) script to initialize the database. Each calls the same setup command; [take a look inside the command](https://github.com/learningequality/ka-lite/blob/master/kalite/management/commands/setup.py) to get a sense of what it's doing).
6. Open a terminal/shell window in the `ka-lite/kalite` directory. Run `python manage.py runserver` (to start the Django development server).
7. Load http://127.0.0.1:8000/ to view the server running in development mode-- you're ready to go!

**Check out our [style guide](Coding guidelines and conventions) for tips on making changes and our [instructions for submitting pull requests](Submitting pull requests) to get your changes included in the main the project!**

### Where does communication happen?

1. Any public, general development questions/announcements can go on the [KA Lite dev Google group](groups.google.com/forum/?fromgroups#!forum/ka-lite-dev). (Join it so you'll receive these messages, too.)
2. Our [HipChat dev room](https://www.hipchat.com/gep6eeoD7) is a public, live chatroom where you can stop by and ask questions or hang out with other developers.
3. Feature requests/bug reports can go on the [GitHub issues page](https://github.com/learningequality/ka-lite/issues).
4. [Like the project on Facebook](https://www.facebook.com/kaliteproject) and [follow it on Twitter](https://twitter.com/ka_lite) to stay in the loop.