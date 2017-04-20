Most database search engine programs use the FASTA file format to store sequence data, so the creation and manipulation of custom FASTA databases is an important step in creating custom proteomic workflows.  This tab provides several common FASTA file functions.

All functions in this tab use the 'FASTA file(s)' field; first select the file or files you want to manipulate, and then click the desired button.  A file dialog will open requesting a path and filename for the output file.

##### Create Partial Database
This allows you to extract a subset of sequences from a larger database, according to a common substring in the sequence headers.  For instance, given a multi-species database where sequences are labelled according to their source organism, the selector string 'HUMAN' would produce a sub-database of human sequences only.

##### Create Reverse Database
False-discovery rate analysis is a vital part of a peptide identification workflow, and this is often done through a combined forward-reverse search where spectra are matched to both a true sequence database as well as a 'reverse' database of the same sequences inverted.  This function produces a reverse database by straightforward sequence reversal.  For identification post-search, header strings from reversed sequences are prefixed with 'rev_'.

##### Create Forward/Reverse Database
As above, except that the output database contains both the reversed and original sequences; this is useful for use with database search engines (e.g., Mascot before version 2.3) where searches against multiple simultaneous databases are not supported.

##### Create Pseudo-Reverse Database
A different method of creating a false-sequence database; given a restriction enzyme definition, this algorithm reverses the sequence on a by-peptide basis.  Restriction sites are uneffected, resulting in a reverse database where attributes such as average number of restriction sites and peptide length are identical to the original database.  According to [(Elias and Gygi, 2007)](http://www.nature.com/nmeth/journal/v4/n3/full/nmeth1019.html) this is a more effective means of performing FDR analysis in some cases.

##### Create Forward/Pseudo-Reverse Database
As above, but both forward and reverse sequences are written into the output file.

##### Combine Databases
Concatenates all selected FASTA files into the output file.