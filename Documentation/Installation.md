# Adding via Git URL
To use the package, you will need to integrate it into a Unity project. In the Unity package manager, you can add it with the git URL. This way you can use the package, but be aware that the imported package is immutable and won't be auto-upgraded. To upgrade to a new release, remove the package from the project and add it again.

![Screenshot__204_](uploads/ccaa3dc19ffe56b0b4610fe69d5c1318/Screenshot__204_.png)

# Adding from disk
## Import of the package
There are different options for importing the packages locally.

### Import as local package from disk
To import a package from a location on your local disk, you first need to clone the corresponding package from the Git repository to any location on your local disk. You further need to open the Unity project that you want to use for development. To import the package, you need to open the Package Manager by selecting "Window" -> "Package Manager" and import the package as shown on the screenshot below.

![pacakgefromdisk](uploads/a904b2eb1e5204f8cc220dcc0985d13d/pacakgefromdisk.png)

After selecting the package.json, the package is added to the project and becomes visible in the Package Manager. Additional packages that are not based on a registry may need to be added in the correct version manually to resolve package dependencies.

Be aware that importing the package from a location on the disk changes the manifest.json file of the Unity project. If there has been a package imported to a project via any other location before (e.g., registry or Git), the import from the local disk will overwrite the manifest.json and the location of the prior import will be lost. In consequence, please assure that you do not commit the manifest.json with references to your local packages into the Git repository when you develop on a package using any of the Intelligent Virtual Human SDK examples!

Further resources:
- [Unity documentation for package import from a local folder](https://docs.unity3d.com/Manual/upm-ui-local.html)

### Import as embedded package into project
The second option is to copy the package as an embedded package directly into the folder structure of a Unity project. For this purpose, the package needs to be copied or linked into the "Packages" folder of the Unity project. If both the Unity project and the package are managed by Git, the package is treated as a nested Git repository, where changes can still be committed to the package repository.

After adding the package to the "Packages" folder, the package is added to the project and becomes visible in the Package Manager. Additional packages that are not based on a registry may need to be added in the correct version manually to resolve package dependencies.

Be aware that adding the package to the Unity project changes the manifest.json file of the Unity project. If there has been a package imported to a project via any other location before (e.g., registry or Git), the import from the local disk will overwrite the manifest.json and the location of the prior import will be lost. In consequence, please assure that you do not commit the manifest.json with references to your local packages into the Git repository when you develop on a package using any of the Intelligent Virtual Human SDK examples!

Further resources:
- [Unity documentation for embedded resources](https://docs.unity3d.com/Manual/upm-embed.html)

### Import as embedded package using submodules
If you want to integrate your environment for developing on Intelligent Virtual Human SDK packages seamlessly into your Unity project that is stored within a Git repository, Git submodels offers a powerful way to integrate the package repositories permanently as embedded packages into your Unity project. It gives the advantage that Git is automatically fetching the required package repositories in the correct version when cloning the main project.

Further resources:
- [Git documentation for submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
