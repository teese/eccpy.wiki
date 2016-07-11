![samplenames](https://github.com/teese/eccpy/blob/master/docs/images/ECCpy_settings_template_samplenames.png)

### Test datafiles
* the sample order and shortnames for the test datafiles are already prepared
* move on to the next step, 

### Your datafiles
* NOTE: adjusting the samplenames tab is OPTIONAL.

To alter sample order, and sample names:
* get a complete list of your samples
 * run the gatherer script once
 * open the output excel or csv file (in analysed sub-directory, located with the settings file)
 * copy the list of sample names
* "short name"
 * paste sample names into the "long name" column of the "samplenames" tab of the settings file
 * if you have long sample names (e.g. (2R,3R,4S,5R)-2-(Hydroxymethyl)-6-(2-nitrophenoxy)oxane-3,4,5-triol 50µM), you can write a short name (e.g. ONPG 50µM) in the shortnames column. The short names will be displayed on the figures.
* "order in figure"
 * number samples as desired
* "standard for normalisation?"
 * write "TRUE" if one of the samples is a control to which the EC50 data should be normalised
 * NOTE: the control sample must be included in every experiment, otherwise the entire experiment will be ignored by the "gatherer" scripts!