mzDesktop provides a GUI interface to the [X! Tandem search engine](http://www.thegpm.org/tandem/), which renders PSM report files into a Multiplierz-compatible format.

### Setup
Before using Tandem with Multiplierz, you must tell Multiplierz where your copy of Tandem is located (if you do not have Tandem, it can be downloaded at the link above.)  Open the File->Preferences dialog and go to the **Comet and Tandem Paths** tab; click **Browse** on the **Path To Tandem Executable** field and select the executable Tandem file.

### Settings and Use
Mouse over Tandem GUI parameter controls for tooltips which describe the use of each one.

#### Notes
* In Tandem, fixed terminal modifications are handled separately from amino acid modifications; see the Protein sub-pane.
* Tandem searches can include a "Refine" step where spectra that produced peptide matches in the first pass are re-searched with different (potentially more stringent, or more diverse) parameters.  If this is unnecessary, simply leave the "Refinement Step" checkbox unchecked; otherwise, the refinement step parameters must be set.
* Natively, Tandem maintains a list of FASTA databases by taxon, and searches are performed by indexing the requested taxon against this list; Multiplierz, for the sake of simplicity and similarity to the interface of other search engines, ignores this step, so you will need to specify a FASTA database(s) directly.  Multiplierz then generates a temporary taxon file which directs Tandem to use this database.