## Tips from software carpentry git session and beyond

## Gotchas from the course:

Course notes:
[https://cemac.github.io/sc-git/](https://cemac.github.io/sc-git/)

* On windows git bash is preferable to use over git CMD as git bash gives you access to useful bash commands
* checkout changes: make sure to stash changes if you're unsure of reverting them
* Undoing a staging `git rm --cached <file>`
* storing credentials if you don't want to use ssh: `git config credential.helper 'cache --timeout=300' `


### Extra Tips

1. **git diff**
You can use verbose time references, quite handy for checking what you've changed since say wednesday 
```bash
 git diff HEAD@{yesterday},
 git diff HEAD@{'2 months ago'}
 git diff HEAD@{'2010-01-01 12:00:00'}
```
2. **pretty terminal git tree**
```bash
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
```
3. **Adding to commits**
Just committed something and noticed a typo and dont want a whole new commit for that typo?
```bash
git add --all; git commit --amend
```
4. **Safer git force push**

```bash
git push --force-with-lease 
```