# How to develop for Intelligent Virtual Human SDK packages
As Unity packages are standalone and cannot be opened directly in the Unity Editor, a Unity project importing the package is recommended to develop for packages of the Intelligent Virtual Human SDK. To allow making changes to the package within Unity, the package must be imported into a Unity project using a mutable local storage location. Packages that are imported directly via Git or the package registry are always immutable.

Once you have imported the package from a local location using any of the [suggested methods](https://git.informatik.uni-hamburg.de/presence/internal/ivh-sdk/packages/ivh-sdk-core/-/wikis/Documentation/Installation#adding-from-disk), you can develop for the package in the same way as for a usual Unity project. However, the difference is that there are now two places where changes can be made. The asset folder of the project and the package for which it is being developed.

![devforpackage](uploads/683b5fc09002719ccd431da6d77fed63/devforpackage.png)

Changes in the assets folder are applied to the Unity project, while changes to the package are always saved within the package folder (either at the location from which the package was imported or where the embedded package was placed). If the package being developed for is managed via a Git repository, the changes to the package must also be committed to the package repository. Accordingly, changes to the project must be committed to the project repository.

Please be aware that all repositories for Intelligent Virtual Human SDK examples and packages are currently set up following the structure established by Git Flow. Git Flow is a branching model for Git, designed to streamline the software development process, focusing on feature development, release preparation, and maintenance. It utilizes a set of well-defined branches like "main", "develop", and "feature" to organize work and deploy code systematically. New features are developed on feature branches and afterwards merged into the develop branch. When doing a release, the develop branch is rebased into the main branch.

Further resources:
- [Unity documentation for packages](https://docs.unity3d.com/Manual/PackagesList.html)
- [Unity documentation for creating custom packages](https://docs.unity3d.com/Manual/CustomPackages.html)
- [Atlassian documentation for Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)