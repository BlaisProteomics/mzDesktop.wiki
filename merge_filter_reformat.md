### Merge/Filter Results
The Multiplierz workflow scheme revolves heavily around tabular data (Excel, CSV or mzD files) for reporting PSM results and other analysis outputs.  This tab handles several common tasks that researchers will want to perform on these files; combining, comparing, and filtering results.

To use this tab, select the files you want to edit, specify the output file name, and select the mode and (if applicable) the key report fields.  There are four modes, which have separate functions:
* Concatenate All : This simply writes a file that is the combination of all given input files.  All files must have the same column set.

The other three modes use the 'Fields to Match' control, which categorizes rows in input reports based on matching the set of fields specified.

* Cross-Report Key : Collects all the unique-field categories and outputs a report which indicates, for each input file, if an exemplar of each category exists in that file.
* Unique-by-File Report : Writes all rows of the input reports into the output file *if* that row is an exemplar of a category that does not exist in any other input file.  The output file is given an additional 'Source' column that indicates the origin file of each row.
* Entries-in-Common Report : The inverse of the Unique-by-File report, this writes all rows of the input reports into the output *if* that row is an exemplar of a category that exists in *all* other input files.

As an example of use, if the 'Peptide Sequence' and 'Variable Modifications' fields are chosen in a standard PSM report, a category corresponds to a chemically distinct peptide.  This could be useful for analyzing, e.g., results from large multi-fraction experiments; the cross-report key indicates which peptides were found in which fraction, the unique-by-file indicates which peptides localized to a single fraction, and entries-in-common (though this would be somewhat pathological) would indicate which peptides somehow came out in all fractions.

### Reformat Reports
This is a simple utility for converting from a set of supported PSM formats to the set of formats supported by mzReport.  Select input files, the input and output formats, and click 'Convert.'