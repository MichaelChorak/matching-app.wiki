# Git Strategy

## **Writing Git commit messages**

> In our git commit messages we are going to describe what we just changed or added in our code editors.   
> If we have made major general changes these will be git commit messages that look something like this:   

```
git commit -m "updates & changes"
```

If we only made changes to a file, then the git commit message will look something like this:

```
git commit -m "index.js database connected"
```

Git commit messages should be descriptive and clear, it's important to describe your changes well if needed to review them later on.

## Branches
We all work on our own branches to make sure we don't mess each other's work up, this is done by creating and checking out a branch.

```
$ git checkout -b <branch_name>
```
## Merging
Once we are error and bug free in our branches, and what we set out to do in said branch, it's time to merge.
Merging is a delicate process that we will respect and patiently deal will.

### Before merging the branches
* Step 1: Request a pull request and notify team members about it
* Step 2: Subsequently, it is examined where the conflicts are located
* Step 3: Following the instruction for fixing conflicts: [Resolving a merge conflict on GitHub](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github)
* Step 4: Merge the branch

