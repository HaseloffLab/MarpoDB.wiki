Four scripts are provided in the `install` directory to detach sections from possible issues that might arise: 
1 - map.sh, 2 - initialise.sh, 3 - annotate.sh, 4 - load.sh

```bash
# Ensure you are in bash in the ENV
bash
# go to the install directory 
cd install
```

## map.sh - Map protein-coding transcribed genes to genome 
This script will run ORF prediction, then map those ORF-containing transcripts to the genome, and generate gene-features for each genomic loci. Four files will be generated in the `data/mapping` directory. In the `map.sh` you might want to change thresholds for `coverage` and `identity` for the mapping step which, will depend on the quality of your data and if you are using a reference genome (different from the transcriptome for the accession you are using) for instance.

First, place your genome file and transcriptome file in the `data` directory. Name them as `genome.fa` and `transcriptome.fa`.

Run the `map.sh`, assign number of threads that the script can use.
```bash
cd $BASE
sh map.sh [NUMBER_OF_THREADS] &
```
Resulting files can be found in the `data/mapping` directory.

## initialise.sh - Load mapped sequences to database
This will take the files generated in the previous step and submit them to the database `DATABASE_NAME`. Transcripts will be assigned database IDs and a `sequences.fa` file will be generated in the `temp` directory ready for performing annotations.
```bash
sh initialise.sh [DATABASE_NAME]
```

## annotate.sh - Annotate database entries
Annotation will be performed by blastp against Uniprot, hmmscan against Pfam-A, and InterproScan with all included analyses. This step might take a long time (up to weeks). You'll need to assign number of threads, and coverage and identity threshold for blastp hits. We suggest using a minimum threshold for coverage of 20 and for identity of 35. This will produce a couple of file in the `data/filtered` directory which contains the annotations for the entries in your database.

You should probably leave this running and go for a holiday in the meantime.

```bash
sh annotate.sh [NUMBER_OF_THREADS] [COVERAGE_THRESHOLD] [IDENTITY_THRESHOLD] &
```

## load.sh - Load annotations to database

```bash
sh load.sh [DATABASE_NAME]
```

Next step, running the [server](https://github.com/HaseloffLab/MarpoDB/wiki/Server-setup).

--
Contact Bernardo Pollak (bp358[at]cam[dot]ac[dot]uk) or Mihails Delmans (md565[at]cam[dot]ac[dot]uk) in the event of problems.