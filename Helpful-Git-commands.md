You should clone from your [forked repo](https://help.github.com/articles/fork-a-repo/) for this to work:

#### Set up your upstream remote
```bash
git remote add upstream git@github.com:learningequality/ka-lite.git
```

#### Update your repo with changes from upstream
BRANCH = branch you want to update

```bash
git checkout $BRANCH
git fetch upstream
git merge upstream/$BRANCH
```

#### Push your branch to your remote repo on GitHub
```bash
git push origin $BRANCH
```

#### Push your current branch to a branch that has a different name
```bash
git push origin $BRANCH:$DIFFERENT_BRANCH
```

#### Restore your working copy to the latest committed version on the current branch
```bash
git reset --hard HEAD
```

#### Find a string amongst all files tracked by Git
```bash
git grep $STRING
```
