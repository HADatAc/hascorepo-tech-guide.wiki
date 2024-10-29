# 6.2. How HASCO/Repo Uses Git

Our version control policy follows a structured flow that guarantees organization and stability in software development. For reference, our approach shares similarities with the Git Flow, which is widely used to organize projects with multiple releases and hotfixes.

More details about Git Flow can be found here: https://ionixjunior.dev/en/git-branching-strategies-a-comprehensive-guide/

## Branches

Every repository has a main branch, a development branch, and at least one release branch.

### Main Branch

The main branch contains a stable version ready for release. This branch reflects the production state, ensuring the code is safe and free from critical bugs.

### Development Branch

Every HASCO/Repo repository has just one _development branch_, which is named "DEVELOPMENT_VX.X". In this case, "X.X" is the version of the branch. A new development branch is created when the previous development branch becomes a release branch and is merged into the main branch. When the newly established release branch is merged into the main branch, a brand new development branch is created from the latest version of main. As we work on functionalities, we create level 3 branches with names that describe the specific change or task. These branches are associated with issues, ensuring clear tracking of activities.

### Release Branches

A repository may have many release branches. Release branches are names "RELEASE_VX.X", where "X.X" is the version of the branch. The latest stable version of the repository is the release branch with the highest version number.

### Hotfixes:

To address critical issues that arise in production, we create hotfix branches from main. Once the problem is resolved, we merge the hotfix into both main and the active development branch (DEVELOPMENT_VX.X), ensuring that the fix is available in all subsequent versions.

## Issues and Pull Requests:

Each change is documented through issues, which are linked to level 3 branches. When a task is completed, we create a Pull Request (PR) for review, and once approved, the level 3 branch is deleted after merging into the development branch.
This process organizes our development and facilitates tracking changes, ensuring all versions are stable and urgent fixes are applied promptly.

## On the use of branches

We HASCO/Repo, as a whole, has a version number which is propagated to every one of its component. This means that the HASCO/Repo V0.6 is the HASCO/Repo that uses the HASCO/API with the branch "RELEASE_V0.6" and the rep module "RELEASE_V0.6". In fact, we see the HASCO/Repo as being the collection of all its repositories. In this case, when a nem HASCO/Repo is released, every development branch of that version becomes a release branch, and a new develop branch is created for every HASCO/Repo repository. In this case, it is not advised to use contents from HASCO/Repo branches that are from different versions.

[Back](Git-and-GitHub)