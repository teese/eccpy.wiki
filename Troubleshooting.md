### ImportError: No module named setuptools
* the python module setuptools sets up the "import eccpy" command.
* setuptools should be included in most scientific python packages, such as Anaconda python 3.5. 
* check the python installation, or install setuptools separately

### Error: "'module' object has no attribute 'to_numeric'"
* python pandas module needs to be updated
* this error was seen on an old version, 0.15.0
* for anaconda python, run "conda update pandas"


### Error: FutureWarning: elementwise comparison failed; 
"FutureWarning: elementwise comparison failed; returning scalar instead, but in the future will perform elementwise comparison, if self._edgecolors_original != str('face'):"
* python matplotlib module needs to be updated
* error seen for old version of matplotlib, 1.4.0, on linux
* for anaconda python, run "conda update matplotlib"

### Figure axes missing (in pdf files)
* some pdf-viewers have problems reading the pdfs created by ECCpy in python.
* try another PDF viewer.

### Int is not subscriptable
* this error occurs when you use numbers as sample names
* add an underscore to your sample names to convert them to text (e.g. 32 -> 32_)

### ValueError: bottom cannot be >= top
* this is caused by extremely long sample names
* it only affects the automated figure creation
* shorten sample names by adding a short name to the "samplenames" tab of the settings excel file.

### RuntimeWarning: overflow encountered in power
* this is only a warning. It should not have any effect.
* It's recommended to check check the fitting for this sample.

### ECCpy says the data is good, but the fit is terrible
* Very rarely, the combination of the Hill equation and python's least-squares fitting algorithm fails completely.
* This can occur where there is a large gap between the secondlast and last dose

![example_no_fit](https://github.com/teese/eccpy/blob/master/docs/images/example_no_fit.png)

* Try deleting the offending first or last datapoints from your input data (they are invariably outside the range of the LD50)
* Email examples to us.

![signac_seine_bei_samois](https://github.com/teese/eccpy/blob/master/docs/images/signac_seine_bei_samois.png)
