### Install Blast
```
mamba create -n blast -c bioconda -c conda-forge blast
```

### Activate the Environment
```
mamba activate blast
```

### To check successful installation
```
blastn -version
```

### Create a custom protein sequence database
```
makeblastdb -in prot.fa -out prot_db -dbtype prot
```

### Create a custom nucleotide sequence database
```
makeblastdb -in nucl.fna -out nucl_db -dbtype nucl
```

### Run your query (nucl) against the database (nucl)
##### Ensure that both the database and query should have nucleotide sequence; switch to blastp for protein sequences
```
blastn -query Ice_nuc.fasta -db Ice_nucleation_db.fasta -word_size 6 -out Ice_nuc_blast.txt -evalue 1e-5 -outfmt "6 qseqid sseqid pident length mismatch gapopen qlen qstart qend slen sstart send evalue bitscore"
```
