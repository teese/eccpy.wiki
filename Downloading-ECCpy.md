**INSTALL ECCPY VIA "DOWNLOAD AND UNZIP" METHOD**
* go to the ECCpy main GitHub page
* click the green "clone or download" link
* download the zip file

![download](https://github.com/teese/eccpy/blob/master/docs/images/clone_or_download.png)

* delete or archive any old versions of ECCpy
* unzip and copy the latest version into the folder of interest
* run `python setup.py` as described [[here|Run setup.py]]
* TO UPDATE ECCPY:
    * repeat the above steps.

**INSTALL ECCPY VIA "GIT" METHOD**

[Quora: What-is-git-and-why-should-I-use-it](https://www.quora.com/What-is-git-and-why-should-I-use-it)

git is a command-line method to install and update ECCpy. It avoids the fuss of downloading and unpacking a zip file for each minor update. Only [[3 simple git commands|List of all commands required to install and run ECCpy]] are necessary.

* install git
* test git
    * open the [[command prompt|List of all commands required to install and run ECCpy]]
    * run `git status`. If git is installed correctly, you should see a list of git commands. If you get the error `'git' is not recognized as a an internal or external command`, add git to the environmental variables as described in the wiki page [[Setup windows environmental variables|Setup windows environmental variables]].
* run `git clone https://github.com/teese/eccpy.git`
    * in the command prompt, navigate to the folder where you want ECCpy to be installed (e.g. D:\EC50_data\ECCpy_program)
    * forgotten DOS? You only need to know [[three simple DOS commands|List of all commands required to install and run ECCpy]].
    * run `git clone https://github.com/teese/eccpy.git`
    * this will install the software in a new folder named eccpy.
* run `python setup.py` as described [[here|Run setup.py]]
* TO UPDATE ECCPY
    * in the command prompt, navigate to the ECCpy folder containing the setup.py file.
    * run `git pull`
    * if the ECCpy fails to update after the pull command, run `git reset --hard origin/master`
* TO REVERT TO A PREVIOUS VERSION OF ECCPY
    * run `git checkout COMMIT_HASH_NUMBER` as described in the [Altlassian tutorial "undoing-changes"](https://www.atlassian.com/git/tutorials/undoing-changes)

### NEXT STEP: [[Installing ECCpy]]