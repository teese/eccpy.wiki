**DOS BASICS**
* How to open the command prompt in Windows
 * type `cmd` in the start menu search box.
 * Hit enter to open `cmd.exe`.
 * Breathe deeply.
 * For further methods including Windows 8 see [link](http://www.digitalcitizen.life/7-ways-launch-command-prompt-windows-7-windows-8)
* `D:` (migrates to drive D:)
* `cd foldertoenter` (enters the folder. You can also add the path, e.g. `cd D:\EC50_data\ECCpy_program`)
* `cd..` (goes up one folder)

**SETUP ECCPY**
* `python setup.py develop`
 * runs a setup program that allows the "import eccpy" statement in python

**GIT**
* `git clone https://github.com/teese/eccpy.git`
 * downloads ECCpy from the GitHub server into a new subfolder, "eccpy"
 * should be run in the directory where you want the eccpy program to be saved
* `git pull`
 * updates ECCpy by downloading the latest version from the GitHub server.
 * needs to be run in the ECCpy program folder
 * will stash a backup of the old ECCpy versions, in case you want to revert to a particular version later
* `git reset --hard origin/master`
 * used when `git pull` doesn't seem to overwrite the local version of the ECCpy script
 * completely replaces ECCpy on your local computer with the latest version from GitHub
 * replace "master" with the version number, if necessary