# denovo-snakeseq

A Snakemake pipeline that turns raw paired-end RNA-seq reads into a **de novo transcriptome assembly** for each sample.
Reads are cleaned step by step, and a quality report is produced at every stop.

## The line

```
  raw reads
      │
      ●  FastQC + MultiQC   quality check
      │
      ●  fastp              trimming
      ●  FastQC + MultiQC   quality check
      │
      ●  Kraken2            contaminant removal
      ●  FastQC + MultiQC   quality check
      │
      ●  SortMeRNA          rRNA removal
      │
      ●  Trinity            de novo assembly
      │
  transcriptome
```

## Quick start

### 1. Get the pipeline

```bash
git clone https://github.com/oscarwallnoefer/denovo-snakeseq.git my_project
cd my_project
```

### 2. Prepare input files

```bash
mkdir 00_rawreads
mv /path/to/your/reads/*.fastq.gz 00_rawreads/
```

> [!NOTE]
> Reads must be paired-end and named `<sample>_1.fastq.gz` / `<sample>_2.fastq.gz`. Samples are detected automatically. To use another folder, change `raw_dir` in the config.

```
my_project/
├── 00_rawreads/
│   ├── sampleA_1.fastq.gz
│   ├── sampleA_2.fastq.gz
│   └── ...
├── config/config.yaml
└── workflow/
```

### 3. Edit config file

```yaml
raw_dir: "00_rawreads"
kraken2_db: "/path/to/kraken2_db/"                   # Kraken2 database folder
sortmerna_db: "/path/to/smr_v4.3_default_db.fasta"   # SortMeRNA rRNA reference
strandedness: "RF"                                   # "RF", "FR" or "unstranded"
```

### 4. Dry run, then run

```bash
snakemake -n -p
snakemake --use-conda --cores 48 --resources mem_mb=550000 -k
```

Adjust `--cores` and `mem_mb` to your machine. The first run creates the conda environments. Run it inside `screen` or `tmux`.

## Output

```
my_project/
├── 00_rawreads/       input reads
├── 01_qc/             FastQC + MultiQC reports on raw reads
├── 02_trimmed/        trimmed reads + fastp reports
├── 03_qc_trimmed/     FastQC + MultiQC reports after trimming
├── 04_kraken2/        clean and contaminated reads + Kraken2 reports
├── 05_qc_decontam/    FastQC + MultiQC reports after decontamination
├── 06_sortmerna/      rRNA-depleted reads
├── 07_trinity/        assemblies (<sample>_trinity.Trinity.fasta) + gene-to-transcript maps
├── config/
├── logs/              one log file per job
└── workflow/
```

## Good to know

> [!WARNING]
> - **Strandedness matters.** It sets Trinity's `--SS_lib_type`. A wrong value raises no error but gives a worse assembly, so check it for every new dataset. All samples in one project must share the same library type.
> - **Reruns.** Adding new reads to `00_rawreads/` processes only the new samples. However, changing a rule, its parameters, a config value it uses, or a conda environment makes Snakemake rerun that step and everything downstream. Always check the dry run first.
> - **Interrupted jobs.** If a SortMeRNA job is interrupted, delete `06_sortmerna/<sample>_tmp/` before relaunching.

## Requirements

- Snakemake ≥ 9 (developed with 9.3.3) and conda or mamba
- A Kraken2 database and a SortMeRNA rRNA reference
- Kraken2 and Trinity jobs are set to 250 GB of memory each

| Tool | Version |
|---|---|
| FastQC | 0.12.1 |
| MultiQC | 1.21 |
| fastp | 0.23.4 |
| Kraken2 | 2.1.2 |
| SortMeRNA | 4.3.7 |
| Trinity | 2.15.2 |

## Author

**Oscar Wallnoefer**, University of Bologna

If you use this pipeline, please cite this repository and the tools it relies on.

<details>
<summary><b>References</b></summary>

<br>

- Andrews, S., 2010. FastQC: a quality control tool for high throughput sequence data. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
- Chen, S., Zhou, Y., Chen, Y., Gu, J., 2018. fastp: an ultra-fast all-in-one FASTQ preprocessor. Bioinformatics 34, i884–i890. https://doi.org/10.1093/bioinformatics/bty560
- Ewels, P., Magnusson, M., Lundin, S., Käller, M., 2016. MultiQC: summarize analysis results for multiple tools and samples in a single report. Bioinformatics 32, 3047–3048. https://doi.org/10.1093/bioinformatics/btw354
- Grabherr, M.G., Haas, B.J., Yassour, M., Levin, J.Z., Thompson, D.A., Amit, I., Adiconis, X., Fan, L., Raychowdhury, R., Zeng, Q., Chen, Z., Mauceli, E., Hacohen, N., Gnirke, A., Rhind, N., Di Palma, F., Birren, B.W., Nusbaum, C., Lindblad-Toh, K., Friedman, N., Regev, A., 2011. Full-length transcriptome assembly from RNA-Seq data without a reference genome. Nat Biotechnol 29, 644–652. https://doi.org/10.1038/nbt.1883
- Kopylova, E., Noé, L., Touzet, H., 2012. SortMeRNA: fast and accurate filtering of ribosomal RNAs in metatranscriptomic data. Bioinformatics 28, 3211–3217. https://doi.org/10.1093/bioinformatics/bts611
- Mölder, F., Jablonski, K.P., Letcher, B., Hall, M.B., Tomkins-Tinch, C.H., Sochat, V., Forster, J., Lee, S., Twardziok, S.O., Kanitz, A., Wilm, A., Holtgrewe, M., Rahmann, S., Nahnsen, S., Köster, J., 2021. Sustainable data analysis with Snakemake. F1000Res 10, 33. https://doi.org/10.12688/f1000research.29032.1
- Wood, D.E., Lu, J., Langmead, B., 2019. Improved metagenomic analysis with Kraken 2. Genome Biol 20, 257. https://doi.org/10.1186/s13059-019-1891-0

</details>

## License

[MIT](LICENSE)
