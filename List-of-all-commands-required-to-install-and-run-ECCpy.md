DON'T PANIC!

DOS BASICS
* `D:` (migrates to drive D:)
* `cd foldertoenter` (enters the folder. You can also add the path, e.g. `cd D:\EC50_data\ECCpy_program`)
* `cd..` (goes up one folder)

SETUP ECCpy
* `python setup.py develop`

GIT
* `git pull`
 * when in the ECCpy program folder, will download latest version from GitHub, and stash a backup of the old version in case you want to revert to it later
* `git reset --hard origin/master`
 * used when `git pull` doesn't seem to overwrite the local version of the ECCpy script
 * completely replaces ECCpy on your local computer with the latest version from GitHub
 * replace "master" with the version number, if necessary