Welcome to the ngsdatanalysis_101 wiki!


```bash
pwd
```

```bash
ls
```

```bash
ll
```

```bash
cd
```


```bash
mkdir scripts data results
```


```bash
mamba create -n seq_analysis
mamba activate seq_analysis
mamba install \
bioconda::nanoplot \
bioconda::nanocomp \
bioconda::fastqc \
bioconda::filtlong \
bioconda::minimap2 \
bioconda::samtools \
biodonda::ivar
```

```bash
mamba create -n seq_analysis \
bioconda::nanoplot \
bioconda::nanocomp \
bioconda::fastqc \
bioconda::filtlong \
bioconda::minimap2 \
bioconda::samtools \
biodonda::ivar \
-y
```

```bash
mamba create –n tb-profiler
mamba activate tb-profiler
mamba install tb-profiler
```

```bash
mamba create -n mtbtyper
pip install numpy pandas scikit-allel
```
