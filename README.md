# Practice Repo

The goal of this repository is to give you practice using Git and GitHub.

## Activity

Assign an issue to yourself.

The dummy feature will consist of creating three Markdown files that answer the following questions:

### File 1

1. What branch are you on?
2. Why can't developers usually edit `main`?

### File 2

1. What letter did this file start showing when you started editing it?
2. When you first create a new file, what does the file explorer show: `U`, `A`, or `M`?
3. If you add this file, what letter does the file explorer show: `U`, `A`, or `M`?

### File 3

1. Create a file called `secret.txt` and add it to `.gitignore`. Why doesn't `secret.txt` appear when you run `git status`?
2. What is the commit hash of the first commit you made?

### Writing Equations
1. For any of the files, add a few equations and make at least one of them incorrect.

## Steps

1. In the forked repository, create a branch named `feature/your-name`.
2. Create a new file for the first set of questions, write the questions and answers, then make one commit and push it to `feature/your-name`.
3. Repeat the process for the second set of questions.
4. After committing and pushing the second file, repeat the process for the third and the writing equations step.
5. Merge `main` into your branch to bring it up to date.

## Pull Request

1. Create a pull request and fill out the template.
2. For **testing**, leave no details or briefly state that testing the feature is always good practice when finishing a feature.
3. For **confirmation of change**, upload one screenshot for each file that you committed.
4. Assign members into pairs so both people review each other's PR.
5. Open the **Files changed** tab in the pull request and comment on an incorrect equation from the other person's PR, asking them to correct it.
6. Review the comments on your revised PR, resolve the requested changes, and mark the comment threads as resolved in GitHub.
7. Make a new commit with your changes and push it to your branch.
8. Approve the other person's PR.
9. Once your PR is approved, merge `main` into your branch if `main` has changed, then merge your branch.

> **Edge case:** If several teammates click merge at the same time, the EM can enable an option in GitHub that allows the first person’s branch to merge while preventing subsequent merges. The other teammates must then pull from `main` again.
