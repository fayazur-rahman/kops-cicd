# Git Workflow Notes
*Started 2026-06-29*

---

## Identity Setup
```bash
git config --global user.name "Fayazur Rahman"
git config --global user.email "fayazur8@gmail.com"
git config --global init.defaultBranch main
```

## SSH Authentication
- Generate: `ssh-keygen -t ed25519 -C "email"`
- Add to agent: `eval "$(ssh-agent -s)"` then `ssh-add ~/.ssh/id_ed25519`
- Add public key to GitHub: Settings → SSH and GPG keys → New SSH key
- Test: `ssh -T git@github.com`

## The Core Rule
**main is always deployable.** Never work directly on main.

## Branch Workflow
```bash
git switch -c feature/name    # create + switch to branch
git branch                    # list local branches
git branch -a                 # list all branches (incl. remote)
git switch main               # switch back to main
git merge feature/name        # merge branch into current
git branch -d feature/name    # delete merged branch
```

## Daily Workflow Commands
```bash
git status                    # what's changed?
git diff                      # see exact changes (unstaged)
git add .                     # stage all changes
git add filename              # stage one file
git commit -m "message"       # commit with inline message
git push origin branch-name   # push branch to GitHub
git log --oneline             # compact commit history
```


## Added a new line
## Commit message convention
##Revert vs Reset

git tag -a v1.1 -m 'always with a message'
