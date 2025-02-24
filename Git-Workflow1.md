# Study Connect Git Workflow

This document outlines our Git workflow, inspired by the Trunk-Based Development model while incorporating short-lived branches for efficient collaboration. This approach ensures a streamlined development process, reducing merge conflicts and enabling rapid iteration.

## Branching Strategy

### 1. Main Branch (Stable Branch)

The main branch is the primary and most stable branch of our repository.

All changes are eventually merged into main after thorough testing and review.

This branch always reflects the latest stable version of Study Connect.

### 2. Short-Lived Feature Branches

Developers create short-lived feature branches from main for each issue or enhancement.

Branch names follow a consistent naming convention, typically derived from GitHub issue titles.

These branches focus on small, self-contained updates to minimize dependencies.

### 3. Pull Requests & Code Reviews

Changes from feature branches are integrated via Pull Requests (PRs).

Every PR undergoes a peer review to maintain code quality and adherence to best practices.

Automated tests run before merging to detect any regressions or issues.

Preview deployments allow for visual inspection of changes before final integration.

### 4. Merging & Deployment

Once a PR is approved and passes CI checks, it is merged into main.

We prefer fast-forward merges to maintain a clean and linear commit history.

The deployment process is automated, ensuring seamless updates to production environments.

## Conclusion

Our Git workflow balances efficiency with stability by leveraging Trunk-Based Development principles while allowing for quick feature iteration. By maintaining a structured branching and review process, we ensure that Study Connect remains a reliable and continuously evolving platform for students at Stuttgart Media University.

