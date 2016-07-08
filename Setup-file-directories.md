The ECCpy program itself is very small, and can be stored in the same location as the datafiles.

An example setup of files would be as follows:

* ECCpy_program
 * contains the python scripts
* settings_file_and_analysed_output
 * contains the excel settings file that controls ECCpy
 * contains also the output from analysis scripts that compare results between different days. ECCpy will create a subfolder called "analysed", and a second subfolder with the date (e.g. 20160708)
* input_datafiles
 * contains all files with dose and response values
* output_curvefit
 * contains all fitted curves, in folders created by ECCpy curvefit