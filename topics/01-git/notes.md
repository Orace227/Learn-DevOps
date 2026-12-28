# 1. Git and GitHub

In DevOps, Git holds more than app code. Servers, pipelines and Kubernetes settings live in it too. A merge can change production, so you need to know exactly what Git is doing.

## Three places your work can be

| Place | What it is |
|---|---|
| Working folder | The files you see and edit |
| Staging area (index) | What will go into the next commit |
| Repository (`.git`) | All saved commits |

`git add` copies a change into staging. `git commit` saves what is staged. If you edit a file after `git add`, the new edit is not in the commit.

`git diff` compares the working folder with staging. `git diff --staged` compares staging with the last commit.

## Commits and branches

A **commit** is a snapshot of the whole project. It also stores its author, message and parent commit. Its ID is calculated from all of that, so changing anything creates a new commit with a new ID.

A **branch** is only a name that points to one commit. That's why creating one is instant. When you commit, the current branch moves forward. **HEAD** means "where I am now".

## Merge and rebase

Both bring two lines of work together.

- **Merge** keeps the history as it happened, and may add a commit with two parents.
- **Rebase** copies your commits on top of another branch. The copies have new IDs.

Don't rebase commits that other people are already using. They will still have the old copies, and the two histories no longer match.

A **conflict** means both sides changed the same place and Git can't choose. It isn't an error. You decide what the final text should be.

## Undoing things

First ask: **has anyone else got this commit?**

| Tool | What it does | Safe after pushing? |
|---|---|---|
| `git restore` | Throws away uncommitted edits, or unstages with `--staged` | Not relevant, nothing was committed |
| `git revert` | Adds a new commit that undoes an old one | Yes |
| `git reset` | Moves the branch to another commit | No, it rewrites history |
| `git reflog` | Lists where HEAD has been on this computer | Yes, it only shows information |

`git reset --hard` and `git restore` can destroy edits you never committed, and Git can't bring those back. Commits are much harder to lose: the reflog normally remembers them for at least 30 days.

## Pull requests

1. Start a branch from an up-to-date `main`.
2. Make a small change with a clear message that says why.
3. Push it and open a pull request.
4. Someone else reviews it.
5. Merge it and delete the branch.

Keep pull requests small. A reviewer can really check 100 lines, but will only skim 2,000.

## Secrets

Deleting a secret in a new commit doesn't remove it. It stays in the older commits, and anyone with a copy can read it.

`.gitignore` only affects files Git isn't tracking yet. A file that is already committed stays tracked.

If a real secret reaches GitHub, **replace it first**, so the leaked one stops working. Clean up afterwards.

## Learn more (free)

- Play: [Learn Git Branching](https://learngitbranching.js.org/). Do "Introduction Sequence" and the first "Push & Pull" levels.
- Pro Git: [Recording changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository), [Branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing), [Reset demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified)
- GitHub: [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow), [Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- Google: [How to do a code review](https://google.github.io/eng-practices/review/)
