# 1. Git and GitHub: exercises

These tell you the goal, not the commands. Get stuck for a while first, then ask the mentor for a hint.

Put your answers in `work/<your-name>/01-git/`. Use a separate throwaway repo, outside this folder, wherever an exercise says so.

## 0. What do I know today?

Before reading the notes, answer from memory in `baseline.md`. No Google and no AI. Wrong answers are fine, because we compare them at the end.

1. What is the difference between `git add` and `git commit`?
2. What is a branch, really?
3. You pushed a commit that broke the app. How do you undo it?
4. You committed a password and deleted it in the next commit. Is it safe now?

## 1. Turn this folder into our repo (Bhavin)

Push this folder to our private GitHub repo and invite Sudip. The folder is already linked to the repo, but nothing is committed yet.

- The main branch is called `main`.
- Personal files are not in the repo: `.you-build-it/` and `.claude/settings.local.json`.
- `Roadmap/` is already a Git repo of its own. Find out what Git does with a repo inside a repo. Then decide what we should do with it, and write down what you chose and what you rejected.

**Done when:** you clone the repo into a new empty folder and find everything Sudip needs and nothing personal.

*Sudip: do the same with a small throwaway repo that has another repo inside it.*

## 2. Agree how we protect `main` (together)

After the first push, every change to `main` should come from a pull request that the other person approved. GitHub's free plan can't enforce this in a private repo, so it only works if we both keep to it.

Write our team rules in your own words in `work/team-rules.md`, and add the file through a pull request. Include what we do if someone pushes to `main` by mistake.

**Done when:** the rules are merged, and you can show from the Git history which changes on `main` came from a pull request and which didn't.

## 3. First pull requests (both)

Each of you adds your own folder and `baseline.md` through a pull request.

**Done when:** each pull request has at least one real question from the reviewer, an answer, and an approval.

## 4. Make a conflict on purpose (together)

Both of you change the same line of the same file, on different branches, in two pull requests. Merge one, then fix the other.

**Done when:** both are merged, and you can explain what the conflict markers mean and why Git couldn't decide by itself.

## 5. Break it and recover (both, throwaway repo)

Create each problem, fix it, and write down which tool you chose and why.

1. A bad commit is already pushed, and a teammate has pulled it.
2. You ran a hard reset and lost a commit you needed.
3. You committed to `main`, but meant to use a new branch. Nothing is pushed yet.

**Done when:** you can redo all three without your notes.

## 6. Leaked secret drill (both, throwaway repo)

Commit a `.env` file with a **fake** password. Delete it in the next commit. Then act as the attacker and get the password back.

**Done when:** you have the password again, and you have written the steps you would take for a real leak, in order, with the reason for that order.

## Extra

- Write a Git hook that stops you from pushing straight to `main`. Why is this weaker than a rule on GitHub's side?
- Write a Git hook in Bash that blocks a commit containing a `.env` file. It must pass `shellcheck` with no warnings. Then find a way to get past your own hook, and explain what that means for security.
- Look inside `.git` and find the file that stores your branch. What is in it?
- Reach the same result once with merge and once with rebase, and compare the two histories.

## Finish

Answer the `baseline.md` questions again under your old answers, without the notes. Then ask the mentor to quiz you. When you pass, update the table in the README through a pull request.
