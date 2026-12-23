# Contributing to DigitalReceipt

This document describes how the workgroup makes changes to the
[DigitalReceipt](https://github.com/OMGStandards/DigitalReceipt) repository.

## Summary

1. Create a branch. Every change goes on its own branch, with no direct commits to `main`.
2. Make your changes and push the branch.
3. Open a pull request (PR) against `main`.
4. At least **one other** workgroup member approves the PR.
5. **Anyone** in the workgroup merges the approved PR.
6. Delete the branch.

```mermaid
flowchart LR
    A[Issue<br/>optional] --> B[Create branch]
    B --> C[Commit and push]
    C --> D[Open pull request]
    D --> E{Review}
    E -- changes requested --> C
    E -- approved --> F[Merge into main]
    F --> G[Delete branch]
```

## 1. Before you start

- Track changes in **GitHub Issues**. For anything bigger than a small fix,
  open an issue first so the group can see the work is planned and discuss it.
- Update your local `main` before you create a branch:

  ```bash
  git checkout main
  git pull
  ```

## 2. Create a branch

All changes, including small ones, are made on a branch.

- `main` is the **only** long-lived branch. Do not create or push to other long-lived
  branches (e.g. `master`).
- Always create your branch from an up-to-date `main`, never from another feature branch.
  Otherwise your pull request will also contain the other branch's commits.
- Check before pushing that you push your own branch, not `main` or `master`:
  `git push origin <your-branch>`.

Name the branch `<type>/<short-description>`, using lowercase words separated by hyphens:

| Type       | Use for                                   | Example                        |
|------------|-------------------------------------------|--------------------------------|
| `feature/` | New schemas, objects, or properties       | `feature/gift-card-tender`     |
| `fix/`     | Corrections to existing content           | `fix/tip-rate-description`     |
| `docs/`    | Documentation only (README, descriptions) | `docs/contributing-guide`      |

```bash
git checkout -b feature/gift-card-tender
```

Keep each branch to one topic. Use separate branches for unrelated changes.

## 3. Make the change

- Commit in small, logical steps. Each commit message should say **what** changed
  and **why**, e.g. `Add rate property to Tip to support percentage-based tips`.
- Follow the conventions already used in the repository:
  - YAML stays valid, and every `$ref` points to an existing file and definition.
  - Names are consistent with the existing files (schema names in UpperCamelCase,
    property names in lowerCamelCase).
  - Descriptions are written in **American English** and are free of spelling errors.
- Push your branch to GitHub regularly:

  ```bash
  git push -u origin feature/gift-card-tender
  ```

## 4. Open a pull request

- Target branch: `main`.
- **Title:** a short summary of the change.
- **Description:**
  - what changed and why
  - the related issue, if there is one (`Closes #12` closes the issue automatically on merge)
  - anything the reviewer should look at closely
- Open a **Draft PR** if the work is not finished but you want early feedback.
- Assign at least one reviewer.

## 5. Review and approval

- At least **one workgroup member other than the author** must approve the PR.
- The reviewer checks that:
  - the content is correct and fits the existing model
  - the conventions in section 3 are followed
  - the PR contains only the changes its description lists
- Discuss in the PR comments. The author answers or fixes each comment.
  The reviewer resolves the comment once it has been addressed.
- If the reviewer requests changes, the author pushes new commits to the
  **same branch**. The PR updates automatically.

## 6. Merge

- **Any** workgroup member may merge a PR once:
  - it has at least one approval from someone other than the author
  - all review comments are resolved
  - there are no merge conflicts with `main` (if there are, update the branch
    from `main` first)
- Use **Squash and merge**, so `main` gets one clean commit per change.

## 7. Clean up

- Delete the branch after merging. GitHub shows a **Delete branch** button on the merged PR.
- Check that the related issue is closed.
- Update your local repository:

  ```bash
  git checkout main
  git pull
  git branch -d feature/gift-card-tender
  ```

## Repository settings (for administrators)

The process above is enforced through a branch protection rule on `main`
(**Settings → Branches → Add branch protection rule**, or **Settings → Rules → Rulesets**):

- [x] Require a pull request before merging
- [x] Require approvals: **1**
- [x] Dismiss stale pull request approvals when new commits are pushed
- [x] Require conversation resolution before merging
- [x] Do not allow force pushes
- [x] Do not allow deletions

Recommended under **Settings → General → Pull Requests**:

- [x] Allow squash merging (and optionally disable merge commits and rebase merging)
- [x] Automatically delete head branches
