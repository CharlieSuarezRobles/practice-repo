# Feature Workflow

## 1. Start with an issue

Open the issue assigned to you by your Engineering Manager (EM), review its requirements, and make sure you understand the work before starting.

## 2. Update `main`

Switch to `main` and update it with the latest changes from the remote repository:

```bash
git switch main
git fetch --all
git pull origin main
```

## 3. Create a feature branch

Create a branch for the feature:

```bash
git checkout -b feature/<branch-name>
```

Use a short, descriptive branch name, such as `feature/add-login-page`.

## 4. Make and commit changes

Complete small tasks separately and commit each task when it is ready:

```bash
git add <path-to-file>
git commit -m "Describe the completed task"
git push origin feature/<branch-name>
```

Regular commits and pushes help preserve your work and make it easier to review.

## 5. Keep the branch up to date

Before creating or updating a pull request, merge the latest `main` branch into your feature branch:

```bash
git switch main
git pull origin main
git switch feature/<branch-name>
git merge main
```

Resolve any merge conflicts, test the result, and push the updated branch:

```bash
git push origin feature/<branch-name>
```

## 6. Create a pull request

Open a pull request from `feature/<branch-name>` into `main`. Include:

- The issue number or link the pull request resolves.
- A summary of the changes made.
- Testing performed or the reasoning for any testing that could not be completed.
- Screenshots or other visuals that demonstrate the changes.
- Any known limitations or follow-up work.

## 7. Complete the review

1. Ask other developers to review the pull request.
2. Respond to and address their comments.
3. Make additional commits when corrections are needed.
4. Resolve comments in GitHub after they have been addressed.
5. Ask reviewers to approve the pull request.

## 8. Merge the feature

After the pull request has been approved and any merge conflicts are resolved:

1. Merge `main` into the feature branch if `main` has changed.
2. Re-run the necessary tests.
3. Merge the feature branch into `main`.

