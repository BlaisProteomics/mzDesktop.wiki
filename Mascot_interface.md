Multiplierz provides an interface to external Mascot servers, compatible with Mascot versions 2.2 and later.  The interface GUI can be opened from the main mzDesktop window in Tools->Mascot.

#### Configuring Mascot server access

A user computer running Multiplierz must be able to access Mascot over the network; an immediate means of testing is to open a web browser and navigate to the Mascot homepage on that server (this will be something of the form e.g., 'https://myserver.mycompany.org/mascot/'.)

Go to File->Preferences in the main mzDesktop window and select the Mascot Server settings panel.  Enter the address of the Mascot server (this will be the same address as displays the Mascot homepage) and the version number.  If you have security enabled (i.e., only registered user accounts can submit searches to the server), indicate that as well.

### Settings

#### Search parameters:
* **Name**, **Email** and **Search Title** : These will show up in the Search Log in your Mascot server, and can be used to identify your search session to other users of the server.
* **Database** : The protein sequence database(s) that will be searched.  Mascot 2.3 and later supports searching multiple databases simultaneously.
* **Enzyme** : The enzyme that was used to digest the sample (if any.)  Enzyme definitions can be viewed in the Enzymes configuration page on your Mascot server.
* **Missed Cleavages** : The number of restriction sites, according to the chosen enzyme, that can be present in a peptide in your sample.
* **Error Tolerant Search** : When enabled, Mascot will survey spectra for an array of unspecified variable modifications.  This setting substantially expands the search space, however, and will cause the search session to take substantially longer.
* **Fixed Modifications** : Chemical modifications that are present on every instance of the corresponding amino acids.  A PSM for a modified peptide will not mention fixed modifications, but they are listed on the "Mascot Header" sheet, if one is produced.
* **Variable Modifications** : Chemical modifications that may or may not be present on the corresponding amino acids.
* **Quantitation** : A chemical labeling scheme that is being used for peptide quantification.  This enforces special rules related to the labeling scheme- e.g., SILAC modifications that work like variable modifications except that either all or no K and R sites are labelled in a given peptide.
* **Precursor Tol** : The mass accuracy of the precursor mass determined from the MS1.  Units can be in parts-per-million (ppm), percent (%), Daltons (Da), or milli-mass units (mmu.)
* **Fragment Tol** : The mass accuracy of ions reported in the MS2.  Units can be likewise.
* **Default Charge** : The charge(s) to assume for spectra where the precursor charge could not be determined, or was not recorded.
* **Instrument** : The instrument definition; this determines what fragment ion types are scored for peptide identification.  Instrument definitions can be viewed on the configuration page on your Mascot server.

#### Report download parameters:

These only apply if the "Download Results After Search Completes" option is selected, and only modify how the search is downloaded from the server.  These options mirror those of the **Download Mascot** tab in the mzDesktop main window.

* **Show Query Data** : Writes a "Mascot Report" sheet into the output file (when the output is an Excel file), which contains details of the search parameters used.
* **First-Rank Peptides Only** : For a given spectrum, several possible peptide hypotheses may be generated; when this option is selected, only the best peptide match for any given spectrum is reported.
* **Include Same-Set Protein Hits** : Returns matches from the Mascot protein assignment algorithm that overlap with each other.
* **Include Sub-Set Protein Hits** : Returns matches from the Mascot protein assignment algorithm that are subsumed by more evidenced proteins.
* **Ion Score Cutoff** : The lowest ion score (or 'Peptide Score') to report.
* **Combine Spectra** : If selected, `multiplierz.post_processing.combine_accessions()` is automatically run on the output after it is downloaded, combining PSMs that differ only by protein assignment into one.
* **FDR Filter** and **Reverse Accession Key**: If selected, `multiplierz.post_processing.calculate_FDR` is automatically run on the output after it is downloaded (and after `combine_accessions()` is run, if selected), filtering PSMs based on a False-Discovery Rate threshold of 1%.  The Reverse Accession Key should match the reverse-sequence accession prefix.