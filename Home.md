
https://1drv.ms/f/c/6700a70ccc5f35aa/Et5QqqSKg_hIokJAEW8uVcABtjVgzBLQzfTKqngIX11DKQ?e=MUDGb3






```bash
conda create -n seq_analysis \
bioconda::nanoplot \
bioconda::nanocomp \
bioconda::minimap2 \
bioconda::samtools
```

```bash
conda create –n tb-profiler bioconda::tb-profiler
```

Delete bcftools that came with tb-profiler installation, re-install bcftools version 1.22
```bash
mamba install bioconda::bcftools=1.22
```
If it does not work, cry, and try again with another method; install from source




```bash
#!/bin/bash

# Create directories for output files 
mkdir -p ../bam_sorted ../mapping_depth ../mapping_coverage

# Loop through each fastq file in the current directory
for fastq in *.fastq.gz; do

# Use dorado aligner to align the fastq file to the reference genome
minimap2 -ax map-ont sequence.fasta "$fastq" | samtools sort -@ 10 -O bam -o "${fastq%.fastq.gz}.sorted.bam"

# Index the sorted BAM file
samtools index "${fastq%.fastq.gz}.sorted.bam"

# Compute mapping statistics
samtools depth "${fastq%.fastq.gz}.sorted.bam" > "${fastq%.fastq.gz}.depth.txt"
samtools coverage "${fastq%.fastq.gz}.sorted.bam" > "${fastq%.fastq.gz}.coverage.txt"

 
# Move the sorted BAM file, index file, and avg depth coverage result files to destination directories
mv "${fastq%.fastq.gz}.sorted.bam"* ../bam_sorted/
mv "${fastq%.fastq.gz}.depth.txt" ../mapping_depth/
mv "${fastq%.fastq.gz}.coverage.txt" ../mapping_coverage/

done
```




```bash
ls * > 1
sed 's/.fastq.gz//g' 1 > 2
for i in $(seq 1 25); do echo "/PWD/"; done > 3
paste -d "" 3 1 > 4
paste -d , 2 4 > 5
```
