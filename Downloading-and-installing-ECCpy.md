**INSTALL ECCPY VIA "DOWNLOAD AND UNZIP" METHOD**
* download the zip file from GitHub
* delete or archive old versions of ECCpy
* unzip and copy the latest version into the folder of interest
* run `python setup.py` as detailed below
* TO UPDATE ECCPY:
 * repeat the above steps.

**INSTALL ECCPY VIA "GIT" METHOD**

[Quora: What-is-git-and-why-should-I-use-it](https://www.quora.com/What-is-git-and-why-should-I-use-it)

git is a convenient method to apply ECCpy updates and switch between versions, but requires use of the command-line.

* install git
* test git
 * open the command prompt (in Windows, type cmd.exe in the start menu search box. Hit enter.)
 * run `git status`. If git is installed correctly, you should see a list of git commands. If you get the error `'git' is not recognized as a an internal or external command`, add git to the environmental variables as described in the wiki page [[Setup windows environmental variables|Setup windows environmental variables]].
* run `git clone https://github.com/teese/eccpy.git`
 * in the command prompt, navigate to the folder where you want ECCpy to be installed (e.g. D:\EC50_data\ECCpy_program)
 * forgotten DOS? You only need to know [[three DOS commands|List of all commands required to install and run ECCpy]].
 * run `git clone https://github.com/teese/eccpy.git`
 * this will install the software in a new folder named eccpy.
* TO UPDATE ECCPY
 * in the command prompt, navigate to the ECCpy folder containing the setup.py file.
 * run `git pull`
 * if the ECCpy fails to update after the pull command, run `git reset --hard origin/master`
* TO REVERT TO A PREVIOUS VERSION OF ECCPY
 * run `git checkout COMMIT_HASH_NUMBER` as described in the [Altlassian tutorial "undoing-changes"](https://www.atlassian.com/git/tutorials/undoing-changes)

**RUN SETUP.PY**
* open the command prompt (in Windows, type cmd.exe in the start menu search box. Hit enter.)
* navigate to the "eccpy" folder where the program is installed. This should contain a file "setup.py".
* run `python setup.py develop`.
* If successful, `Finished processing dependencies for eccpy` should be displayed.

![python_setup.py](https://github.com/teese/eccpy/blob/master/docs/images/python_setup-py_develop.png)
