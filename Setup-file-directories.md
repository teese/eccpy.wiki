TYPICAL FOLDER SETUP: CREATE THE FOLLOWING FOLDERS IN A SINGLE DIRECTORY
* ECCpy_program
    * contains the python scripts
* settings_file_and_analysed_output
    * contains the excel settings file that controls ECCpy
    * contains also the output from analysis scripts that compare results between different days. ECCpy will create a sub-folder called "analysed", and a second subfolder with the date (e.g. 20160708)
* input_datafiles
    * contains all input files with dose and response values (text, excel, microplate reader output, etc)
    * TIP: for convenient sorting and readability of analysis scripts, start each input file with the date, e.g. "20160611_EC50_MTT_streptomycin.txt". Try to avoid non-ASCII characters, as the output folders will be named according to the input files.
* output_curvefit
    * contains all fitted curves, in folders created by ECCpy curvefit program

![folder example](https://github.com/teese/eccpy/blob/master/docs/images/EC50_data_folder.png)


REGARDING FILESIZES
* the ECCpy program itself is small (<10MB, even with templates and wiki images)
* the input filesizes are usually small
* the curvefit outputs are larger, ~8MB for an experiment with 32 fitted curves.
* the analysis outputs (in the settings folder) are small, <2MB

### NEXT STEP [[Downloading ECCpy]]