# 5.2. How HASCO/Repo Uses Git

### Branches

Every repository has a main branch, a development branch, and at least one release branch. 

### Development Branch

Every HASCO/Repo repository has just one _development branch_, which is named "DEVELOPMENT_VX.X". In this case, "X.X" is the version of the branch. A new development branch is created when the previous development branch becomes a release branch and is merged into the main branch. When the newly established release branch is merged into the main branch, a brand new development branch is created from the latest version of main.  

### Release Branches

A repository may have many release branches. Release branches are names "RELEASE_VX.X", where "X.X" is the version of the branch. The latest stable version of the repository is the release branch with the highest version number.

[Back](Git-and-GitHub)