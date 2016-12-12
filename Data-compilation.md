## Data compilation

### Map gene-coding transcribed genes to genome 
Point the addSequences.sh script to the transcriptome and genome files, include a DATABASE name and the number of threads that the script can use.
```bash
cd $BASE
nohup sh addSequences.sh [TRANSCRIPTS FILE] [GENOME FILE] [DATABASE NAME] [NUMBER OF THREADS] &
```
### Load mapped sequences to database
```bash
initialize.sh data/trans.fa data/genome.fa data/pep.fa data/map.gff3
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