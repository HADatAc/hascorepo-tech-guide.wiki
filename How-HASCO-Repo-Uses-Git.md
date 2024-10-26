# 5.2. How HASCO/Repo Uses Git

### Branches

Every repository has a main branch, a development branch, and at least one release branch. 

### Development Branch

Every HASCO/Repo repository has just one _development branch_, which is named "DEVELOPMENT_VX.X". In this case, "X.X" is the version of the branch. A new development branch is created when the previous development branch becomes a release branch and is merged into the main branch. When the newly established release branch is merged into the main branch, a brand new development branch is created from the latest version of main.  

### Release Branches

A repository may have many release branches. Release branches are names "RELEASE_VX.X", where "X.X" is the version of the branch. The latest stable version of the repository is the release branch with the highest version number.

### On the use of branches

We HASCO/Repo, as a whole, has a version number which is propagated to every one of its component. This means that the HASCO/Repo V0.6 is the HASCO/Repo that uses the HASCO/API with the branch "RELEASE_V0.6" and the rep module "RELEASE_V0.6". In fact, we see the HASCO/Repo as being the collection of all its repositories. In this case, when a nem HASCO/Repo is released, every development branch of that version becomes a release branch, and a new develop branch is created for every HASCO/Repo repository. In this case, it is not advised to use contents from HASCO/Repo branches that are from different versions.

[Back](Git-and-GitHub)