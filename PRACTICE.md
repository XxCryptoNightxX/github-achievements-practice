# GitHub practice guide

This repository is a sandbox for learning the GitHub workflow. Keep changes small and reversible, and never include secrets.

## 1. Plan a change

Choose one small documentation improvement. Write down why it helps and what a reviewer should check.


## 2. Create a branch

Start from the latest main branch and give the new branch a descriptive name. Make one focused change there rather than editing main directly.


## 3. Open a pull request

Compare the branch with main, then open a pull request. Summarize the change, its purpose, and how it was checked.

## 4. Review the changes

Read the Files changed tab and check that the diff matches the plan. Run any relevant checks, address feedback, and avoid committing secrets or unrelated files.

## 5. Resolve conflicts

If GitHub reports a conflict, compare both versions and keep the intended content. Remove conflict markers, review the result, and rerun relevant checks before merging.

## 6. Merge the pull request

Once checks and reviews are complete and the branch is mergeable, choose the repository's merge method. Confirm the merge and verify the result on the main branch.

## 7. Clean up

After merging, delete the merged branch if it is no longer needed. Update your local main branch before starting the next change.
