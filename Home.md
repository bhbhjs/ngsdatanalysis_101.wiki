```bash
conda create -n seq_analysis \
bioconda::nanoplot \
bioconda::nanocomp \
bioconda::minimap2 \
bioconda::samtools \
biodonda::ivar \
-y
```

```bash
conda create –n tb-profiler bioconda::tb-profiler -y
```

Delete bcftools that came with tb-profiler installation, re-install bcftools version 1.22
```bash
mamba install bioconda::bcftools=1.22
```
If it does not work, cry, and try again with another method; install from source
