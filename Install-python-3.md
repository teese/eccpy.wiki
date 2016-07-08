Python is a cross-platform programming language that is popular among engineers and scientists.

For users new to python, we recommend installing the Anaconda python distribution. This includes all necessary modules required by ECCpy (numpy, scipy, pandas, matplotlib).

Installation:
* look for "Anaconda Python" in a search engine
* download python 3 (e.g. python 3.5)
* install (as administrator, if necessary)
* TIP: many online videos are available showing step-by-step python installation ([Link](https://www.youtube.com/watch?v=KH2yIk03jFc))

Testing:

![Windows_system32_cmd_test_python](https://github.com/teese/eccpy/blob/master/docs/images/Windows_system32_cmd_test_python.exe.png)
* open up a command-line console
 * (in Windows) type `cmd.exe` in the start menu search box. Hit enter.
* type `python --version`
* if the output includes a version number, python is correctly installed
* if the output is `python is not recognized as a an internal or external command`
 * find the python exe file (typically `C:\Anaconda3\python.exe`)
 * copy the full path `C:\Anaconda3\python.exe`
 * paste into the console (right-click, "paste"), hit enter
  * if python starts, and the python prompt is shown `>>>`, python is installed correctly, but windows environmental variables do not correctly point to the python exe file. Follow instructions on "setup windows environmental variables".
