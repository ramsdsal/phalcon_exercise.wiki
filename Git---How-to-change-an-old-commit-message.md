## Currently a git replace might do the trick.

In detail: Create a temporary work branch

```git
$git checkout -b temp
```
Reset to the commit to replace

```git
$git reset --hard <sha1>
```
Amend the commit with the right message

```git
$git commit --amend -m "<right message>"
```
Replace the old commit with the new one

```git
$git replace <old commit sha1> <new commit sha1>
```
go back to the branch where you were
```git
$git checkout <branch>
```
remove temp branch
```git
$git branch -D temp
```
push
done.