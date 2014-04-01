### Issue format:
`[title]` *1-sentence description of the issue* 

`[body]`
**Branch**: *branch you saw the issue on*

**Commit**: *commit of the branch your issue is on. To get this information, run `git describe` on the commandline.*

**Expected Behavior**: *1-2 sentence description of what you expected to happen*

**Expected Behavior**: *1-2 sentence description of what is currently happening*

**Steps to reproduce**: *steps a developer can take to reproduce the bug*

*Screenshot(s) of bug, if possible*

### Example of a good issue

`[title]` *Deleting a facility from the "overview" page shows a JSON page in the browser.*" 

`[body]`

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

[title] Deleting a facility doesn't work.

[body]
I clicked the delete link but I just saw JSON.

