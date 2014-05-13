Create a new issue by [signing in](https://github.com/login) to GitHub, visiting our [issues page](https://github.com/learningequality/ka-lite/issues) and clicking the green "New Issue" button. Please create your issue in the format specified below. 

### Issue format:
`[issue title]` 

*1-sentence description of the issue* 

`[issue body]`

**Branch**: *branch you saw the issue on*

**Expected Behavior**: 

*1-2 sentence description of what you expected to happen*

**Current Behavior**: 

*1-2 sentence description of what is currently happening*

**Steps to reproduce**: 

*steps a developer can take to reproduce the bug*

*Screenshot(s) of bug, if possible*

### Example of a good issue

`[issue title]` 

Deleting a facility from the "overview" page shows a JSON page in the browser. 

`[issue body]`

**Branch**: develop

**Expected Behavior**: 

When clicking the "delete" button on the facility, the facility would be deleted and the "overview" page would be reloaded.

**Current Behavior**:

The facility is deleted, but the "overview" page no longer shows--a JSON blob is shown (see screen shot below).

**Steps to reproduce**: 

1. Log in as the administrator.
2. Create a new facility
3. Click the "overview" navbar link.
4. Next to the facility, click on the "delete" icon.

![image](https://cloud.githubusercontent.com/assets/4072455/2564687/5af41660-b8a6-11e3-9e92-d749a4a37167.png)


### Example of a bad issue

`[issue title]`

Deleting a facility doesn't work.

`[issue body]`

I clicked the delete link but I just saw JSON.

