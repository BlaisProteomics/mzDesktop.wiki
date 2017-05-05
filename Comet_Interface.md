The mzDesktop provides a GUI interface to the [Comet database search engine](http://comet-ms.sourceforge.net/), which produces Multiplierz-compatible PSM result tables.

### Setup
Before using Comet with Multiplierz, you must tell Multiplierz where your copy of Comet is located (if you do not have Comet, it can be downloaded at the link above.)  Open the File->Preferences dialog and go to the **Comet and Tandem Paths** tab; click **Browse** on the **Path To Comet Executable** field and select the executable Comet file.

### Use and Parameters
Most of the parameters in the search options are self-explanatory, given familiarity with proteomic bioinformatics.  Select a MS data file in the **Data File** field, a FASTA database file in the **Database** field, and if desired, a pre-existing Comet parameter file in the **Parameter File** field.  Once you have selected the search settings desired, you can click **Save Parameters** to save these settings to the selected parameter file, or **Run Search** to initiate a Comet search session.

A few notes:
* The GUI supports use of Comet's internal decoy-database FDR search; this generates the reversed-sequence database during the search, so the use of a manually-created reverse-sequence database is not necessary.  Reverse database "hits" will be marked with the **Decoy String** specified.
* The enzyme selections shown in the **Enzyme** control are read from the selected parameter file (or the Comet default values.)  This can be altered by manually editing a Comet data file to include desired novel enzyme definitions, and opening that with the **Parameter File** field.
* Since the Comet parameter file format does not save the identity of chemical modifications, modifications loaded from saved parameter files are shown only as mass deltas with their associated amino acid sites.  Otherwise these entries work identically to the named, Unimod-derived modification definitions.