# Table of content

1. [Branch and commit naming](#branch-and-commit-naming)
2. [Branching strategy](#branching-strategy)

# Branch and commit naming
[Content](#table-of-content) | [Next](#branching-strategy)


### Introduction to Branch and Commit Naming
Effective organization and clarity in branch and commit naming are essential to maintaining an orderly workflow and a coherent understanding of project progress. This section outlines guidelines for naming branches and writing commit messages.

### Branch Naming:
To ensure a consistent and easily understandable branch structure, the following naming convention will be adopted:

Branch Naming Format: `[Project prefix uppercase]-[#task]-minimal_description`

### Commit Naming:
Descriptive and consistent commit messages are essential to tracking progress and understanding changes made to the codebase. The following convention will be followed:

Commit Naming Format: `[Project prefix uppercase]([#task]): Title of the task description`

Commit Description: The description should be in the past tense and reflect the changes made in the commit in a clear and concise manner.

### Examples:
- Branch: `PWA-64-next-auth-poc`
- Branch: `EDW-456-add-first-project-documentation`
- Branch: `SBE-54-improve-search-algorithm`
- Commit: `PWA(#567): Implemented user registration functionality`
- Commit: `PWA(#567): Corrected validation error in login form`
- Commit: `EDW(#567): Added branching and commits wiki page`
- Commit: `SBE(#567): Created new role for access control`

# Branching Strategy
[Prev](#branch-and-commit-naming) | [Content](#table-of-content) 

The branching strategy defines how branches will be organized in the repository and how merges will be managed. The following branch structure will be used:

- **Main branch:** This is the main and stable branch of the project. Final and stable versions of the software will be based on this branch. The Main branch is derived from successful merges from the Development branch.

- **Development branch:** The development branch serves as the base for all implementations and changes in the project. Feature, bug, enhancement, and refactoring branches will be derived from this branch. Only this branch will have permission to perform merges into the Main branch.

- **Implementation branches (Features, Bugs, Enhancements, Refactorings):** These branches will be derived from the Development branch and will be used to work on specific tasks. Each implementation branch must follow the established work rules, including the Definition of Ready and Definition of Done.

### Merge strategy: Rebase
The "rebase" merge strategy will be used to maintain a clean and organized commit history in the implementation branches. Before an implementation branch is merged into the Development branch, a rebase of the implementation branch onto the Development branch will be performed. This will help incorporate the latest changes from the Development branch and maintain a linear and coherent commit history.

### Release process:
- When the Development branch is deemed ready for release as a new version, a merge of the Development branch into the Main branch will be carried out.
- Each successful merge into the Main branch will be considered a "release"