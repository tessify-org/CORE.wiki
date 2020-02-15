## Introduction

Most of the time you'll start development of a package within an existing Laravel application. Eventually the time will come that it should be published or you want to track progress on it in a separate repository. This is a short guide on how make that happen.

We had to do this for the Core package as well so we'll be using the core package as an example here.

## Actions to perform

1. Create a new repository on GitHub for your project
2. Clone your entire project to the desired location on your machine and name it after the new repo
```
cd ~/Code/Packages/Tessify
git clone https://github.com/tessify-org/CORE-PoC.git Core
```
3. Now we'll ```cd``` into the Core directory which is now a full clone of our original repository/project. Stay in the root as the following command will have to be ran from the top level of the working tree.
```
cd Core
```
4. Now we'll perform the following git command which will delete all files except the ones in our current directory, so we'll be left with only the package's code.
```
git filter-branch --subdirectory-filter packages/Tessify/Core -- --all
```
5. At this point we'll be a clone of the original repository but we'll only have the package's code. So let's change the remote to our fresh repository designated for this package. In our case, we had to authenticate using SSH to get step 6 to work without a hassle. So we actually used the second command
```
git remote set-url original https://github.com/tessify-org/CORE.git
git remote set-url original git@github.com:tessify-org/CORE.git
``` 
6. Push the package's code to it's repository.
```
git push
```
7. Awesome! Package has been seperated, now it needs to be loaded properly in the original project. ```CD``` into our original repository/project. In our case:
```
cd ~/Code/Websites/CORE
```
8. Remove the files from git tracking by running the following commands:
```
git rm -r packages/Tessify/Core
git commit -m "Removed package from tracking in prep for submodule"
```
9. Load in the submodule afterwards:
```
git submodule add git@github.com:tessify-org/CORE.git packages/Tessify/Core
git commit -m "Loaded in the Core package as a submodule"
```
10. Run the following command to ensure you have the latest version of the submodule (according to the docs):
```
git submodule update --init --recursive
```
11. Done!

### Sources

This guide was derived from the following sources:

- [Stackoverflow](https://stackoverflow.com/questions/12514197/convert-a-git-folder-to-a-submodule-retrospectively)
- [GitHub Blog](https://github.blog/2016-02-01-working-with-submodules/)