![settings files](https://github.com/teese/eccpy/blob/master/docs/images/ECCpy_settings_template_files.png)
* move/copy your files containing dose and response data to your "input_datafile" directory
* fill out the files tab of the settings excel file
 * "input file directory" / "output file directory" : paste folder path
 * "response data file" : paste filename
 * "dose conc file" : paste filename, or "None" if dose data is in the response data file
 * "run_curvefit" : set TRUE to calculated EC50 values
 * "run_gatherer" : set TRUE to gather and compare the EC50 values from multiple experiments
 * "response dataformat" : this text string depends on your input data format
* NOTE: for further details regarding the "files" tab, see the "explanations" tab
* NOTE: colours and formatting will be ignored