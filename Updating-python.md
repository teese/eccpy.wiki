**UPDATING ANACONDA PYTHON AND ASSOCIATED MODULES**
* open the [[command prompt|List of all commands required to install and run ECCpy]]
* run `conda update conda`
 * a list of modules should appear, which will be installed or updated in order to obtain the latest anaconda version. NOTE this may replace the current version of python with a newer version.
 * type `y` to proceed with the update
* NOTE: `conda update python` would update python to the latest version. However to maximise compatibility issues we recommend updating pandas instead (see below), and using whichever python version is automatically installed as a dependency.
* run `conda update scipy`
 * a list of modules to update should appear
 * type `y` to proceed with the update
* run `conda update matplotlib`
 * a list of modules to update should appear
 * type `y` to proceed with the update
* run `conda update pandas`
 * a list of modules to update should appear
 * type `y` to proceed with the update
* TIP: run `conda install MODULENAME` to install any modules that seem to be missing
* TIP: close and restart the juypter/ipython notebook after updating python modules
* TIP: if you are not using anaconda python, similar commands exist for pip, e.g. `pip install pandas --upgrade`

### NEXT STEP : [[Setup file directories]]