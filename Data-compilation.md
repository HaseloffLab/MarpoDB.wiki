## Data compilation

Four scripts are provided in the install directory to detach sections from possible issues that might arise: 
1 - map.sh
2 - initialise.sh
3 - annotate.sh
4 - load.sh

### Map.sh - Map protein-coding transcribed genes to genome 
This script will run ORF prediction, then map those ORF-containing transcripts to the genome, and generate gene-features for each genomic loci. Four files will be generated in the data/mapping directory.

Point the map.sh script to the transcriptome and genome files, include a DATABASE name and the number of threads that the script can use.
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