Python is a programming language that is powerful but easy to learn. It is free, platform-independent, and particularly popular among engineers and scientists.

To run ECCpy we recommend the Anaconda python distribution. This includes all necessary modules (numpy, scipy, pandas, matplotlib). If you already have python 3 installed, you could also install and update these modules separately.

**Python 3 Installation:**
* find the "Anaconda Python" download page
* download python 3 (e.g. python 3.5)
* install (as administrator, if necessary)
* TIP: many online videos are available showing step-by-step python installation ([Link](https://www.youtube.com/watch?v=KH2yIk03jFc))

**Python 3 Test:**
* open up a command-line console
 * (in Windows) type `cmd.exe` in the start menu search box. Hit enter.
* type `python --version`
* if the output includes a version number, python is correctly installed
![Windows_system32_cmd_test_python](https://github.com/teese/eccpy/blob/master/docs/images/Windows_system32_cmd_test_python.exe.png)
* if the output is `python is not recognized as a an internal or external command`
 * find the python exe file (typically `C:\Anaconda3\python.exe`)
 * copy the full path `C:\Anaconda3\python.exe`
 * paste into the console (right-click, "paste"), hit enter
  * if python starts, and the python prompt is shown `>>>`, python is installed correctly, but windows environmental variables do not correctly point to the python exe file. Follow instructions on "setup windows environmental variables".

**Python 3 Update:**
* `conda update python` would be the command to update to the latest version. However to avoid compatibility issues we would recommend updating the python pandas module instead (`conda update pandas`).