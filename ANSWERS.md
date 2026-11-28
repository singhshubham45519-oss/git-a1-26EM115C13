# Assignment 1 – Campus Canteen Menu

## Q1. Nothing added to commit

This message appears when we try to commit without staging our files. Git needs us to add the files first. We can use git add filename and then git commit to save the changes.

## Q2. Difference between git diff and git diff --staged

git diff shows changes that have not been staged yet.

git diff --staged shows changes that have been added to the staging area but not committed.

In this assignment, I used git diff after changing the menu and git diff --staged after running git add menu.txt.

## Q3. What happens if manager.env is already committed?

Adding manager.env to .gitignore does not stop Git from tracking it because Git already knows the file.

We can use git rm --cached manager.env to stop tracking the file while keeping it on our computer.

## Q4. Difference between git restore and git restore --staged

git restore filename removes unstaged changes from the working file and restores its previous committed version.

git restore --staged filename removes the file from the staging area but keeps its changes in the working directory.

## Q5. Why are good commit messages important?

Good commit messages explain what changes were made in a commit. Messages like Add initial canteen menu or Update menu items and prices make the history easier to understand.

The assignment asks us to rewrite a previous commit message, but its ground rules also say not to rewrite commit history. I will clarify this conflicting instruction with the instructor before amending a commit.
