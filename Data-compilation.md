## Data compilation

### Map gene-coding transcribed genes to genome 
Point the addSequences.sh script to the transcriptome and genome files, include a DATABASE name and the number of threads that the script can use.  

This will run ORF prediction, mapping of ORF containing transcripts to the genome and definition of features in the genomic loci. Afterwards, a mapped ORF FASTA file, its peptide translation FASTA file and a mapping file will be generated.
```bash
cd $BASE
nohup sh addSequences.sh [TRANSCRIPTS FILE] [GENOME FILE] [DATABASE NAME] [NUMBER OF THREADS] &
```

### Load mapped sequences to database
```bash
initialize.sh
```

### Annotate
Obtain database entries and perform annotation
```bash
Do something
```
### Load annotations to database
```bash
Load annotations...
```
Cleanup InterpoScan results HTML files for loading directly into the webapp.

```bash
# in process
```

Contact Bernardo Pollak (bp358[at]cam[dot]ac[dot]uk) or Mihails Delmans (md565[at]cam[dot]ac[dot]uk) in the event of problems.