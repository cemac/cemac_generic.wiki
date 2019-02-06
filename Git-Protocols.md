# Good working practices for GitHub

:construction: In Progress :construction: 

# Branches

* **master**: For minor updates and documentation updates or intial dev phase with one worker
* **Dev1**: create sensible named braches e.g. feature thats being introduced
* **Dev2**: new braches for new features, can be done simulateously. 

```bash
git branch testing -m ":evergreen_tree: created test branch"
git checkout testing
# swap back
git checkout master
# merge
git merge testing -m ":twisted_rightwards_arrows:"
# or 
git push origin testing:master
```

When features are complete can merge back into master.

to delete branches run `git branch -D branchname`

# Releases/ tags

Good practice when taking over work is to tag the original version.

1. Clean: use command line or web interface
  ```bash
  git tag -a v1.0 -m ":bookmark: v1.0 original version"
  git push --tags origin master
  ```
2. Retrospectively: commandline only use commit ID
  ```bash 
  git tag -a v1.2 9fceb02 -m "Message here"
  git push --tags origin master
  ```
These tags can be used to allow for DOI to credit the original author only for example, allow people to clearly see the difference by viewing set snap shots.

# Difference

Difference between remote and 

```bash
git diff branch_1..branch_2
# Remote vs local
git diff remotes/origin/some-branch my-local-branch
# commonly remote vs local
git diff remotes/origin/master master
```

# DOI 

*comming soon*

