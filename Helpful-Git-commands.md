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