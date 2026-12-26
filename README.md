## Git Branching and Pull Request Workflow

This section explains how feature branches and pull requests are used to manage project changes.

### Branching Strategy

Feature branches allow developers to work on separate updates without directly modifying the main branch.

### Branches Created

- `feature/update-readme` – Updated the project introduction and objectives.
- `feature2` – Added additional project information.
- `feature/add-documentation` – Added documentation about the Git branching and pull request workflow.

### Pull Request Process

1. Create a feature branch from `main`.
2. Make the required changes.
3. Commit the changes with a meaningful commit message.
4. Open a pull request.
5. Review the changes.
6. Merge the pull request into `main`.

### Why Use Pull Requests?

Pull requests help developers review code, discuss changes, identify mistakes, and maintain code quality before merging changes into the main branch.
## Project Status

## Project Status

This project is actively maintained and is currently under development and learning.

## Merge Conflict Demonstration

An intentional merge conflict was created in this project to understand how Git handles conflicting changes.

### How the Conflict Was Created

1. Created two branches: `conflict-branch-one` and `conflict-branch-two`, both from `main`.
2. Modified the same `Project Status` section in both branches with different content.
3. Merged `conflict-branch-one` into `main`.
4. Opened a pull request from `conflict-branch-two` into `main`.
5. GitHub detected a merge conflict in `README.md`.

### How the Conflict Was Resolved

1. Opened the conflict resolution editor.
2. Reviewed the different versions of the Project Status section.
3. Combined the changes into one meaningful statement.
4. Removed the Git conflict markers.
5. Marked the file as resolved and committed the resolution.
6. Successfully merged the pull request into `main`.

### Final Resolution

The final project status is:

"This project is actively maintained and is currently under development and learning."

This exercise helped demonstrate why conflict resolution is important when multiple branches modify the same file.
