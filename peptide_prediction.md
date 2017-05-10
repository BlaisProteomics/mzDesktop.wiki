The Peptide Prediction tab provides utilities for predicting fragmentation, digestion, and fragment ion identity.

### Fragmentation
Given a peptide string in the 'Peptide' field and a set of ion types, displays the expected set of fragment ions that could be produced.  See [this page](https://en.wikipedia.org/wiki/De_novo_peptide_sequencing) for information about fragmentation ion types.

### Digestion
Given a set of sequences in FASTA format and a restriction enzyme, displays the corresponding set of possible digested peptides.

### Sequence
Given a mass value and expected peptide length, gives the set of possible peptides of that mass.  **Note** that due to the inherent computational complexity of this function, queries with large masses or peptide lengths will either fail or take a very long time to complete; in general, only peptides of length up to four can be predicted via this method.