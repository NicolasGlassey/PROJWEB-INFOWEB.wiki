## Initialise a repository with git & git workflow

Initialise local repository

```bash
git init
```

Initialise local repository with git workflow

```bash
git flow init
```

Initialise it with the defaults values
Then create .gitignore file
```bash
touch .gitignore
```
Put the following code in it
```
# Covers JetBrains IDEs: IntelliJ, RubyMine, PhpStorm, AppCode, PyCharm, CLion, Android Studio, WebStorm and Rider
# Reference: https://intellij-support.jetbrains.com/hc/en-us/articles/206544839

# User-specific stuff
.idea/**/workspace.xml
.idea/**/tasks.xml
.idea/**/usage.statistics.xml
.idea/**/dictionaries
.idea/**/shelf

# Generated files
.idea/**/contentModel.xml

# Sensitive or high-churn files
.idea/**/dataSources/
.idea/**/dataSources.ids
.idea/**/dataSources.local.xml
.idea/**/sqlDataSources.xml
.idea/**/dynamic.xml
.idea/**/uiDesigner.xml
.idea/**/dbnavigator.xml

# Gradle
.idea/**/gradle.xml
.idea/**/libraries

# Gradle and Maven with auto-import
# When using Gradle or Maven with auto-import, you should exclude module files,
# since they will be recreated, and may cause churn.  Uncomment if using
# auto-import.
# .idea/artifacts
# .idea/compiler.xml
# .idea/jarRepositories.xml
# .idea/modules.xml
# .idea/*.iml
# .idea/modules
# *.iml
# *.ipr

# CMake
cmake-build-*/

# IntelliJ
out/
```
## Define the remote
You need to define the remote and create the master branch, to do this use the following commands
```bash
git push -u origin masterit remote add origin https://github.com/NicolasGlassey/PROJWEB-INFOWEB.git
```
then run
```bash
git branch -M master
```
and finally
```bash
git push -u origin master
```
You need to be invited to collaborate to the distant repository to be able to execute the last command. If you are not,  run the last command one more time once you are invited
## Create feature branch
Run this command to create a new feature branch
```bash
git flow feature start LoginBackEnd
```
Then commit this running these commands
```bash
git add .
```
```bash
git commit -m "Login Backend added"
```
Then push it on the distant repository, if it is your first time pushing on this branch you'll need to execute this command
```bash
 git push --set-upstream origin feature/loginBackend
```
if not then just run
```bash
git push
```
## Finish a feature branch
To finish a feature branch you'll need to run
```bash
git flow finish loginBackEnd
```
you don't need to specify the branch name if you already are on this branch, you can just run
```bash
git flow finish
```
Now you should be on the develop branch with all the files from the feature branch. You need to push it to the remote. If it is your first time pushing on this branch you'll need to execute this command
```bash
 git push --set-upstream origin develop
```
if not then just run
```bash
git push
```
## Restore a file to its last commit state
To restore the file to its last commit state just run
```bash
git restore data/users.json
```
## Remove cached datas
to remove cached datas run this
```bash
git rm -r --cached .
```
## Merge two branches into a new feature branch
If you need to merge two branches but you're not sure the code is working just follow these steps
First create a new feature branch, run this
```bash
git flow feature start adsShop
```
Then merge the first branch, if you have it up to date with the remote just run this:
```bash
git merge feature/adsFrontEnd
```
If not then first run this:
```bash
git checkout feature/adsBackEnd
git pull
git checkout feature/adsShop
```
Then just run the first command
Repeat it on both branches
Once you're done you'll need to delete the branches you've merged:
```bash
git branch -d feature/adsBackEnd
git branch -d feature/adsFrontEnd
git remote update origin --prune
```

