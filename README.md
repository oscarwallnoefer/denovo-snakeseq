# denovo-snakeseq
Snakemake workflow for de novo transcriptome assembly

denovo-snakeseq takes paired-end RNA-seq reads from raw FASTQ files to a *de novo* transcriptome assembly for each sample. Before assembly, reads are trimmed, screened for contaminants, and depleted of rRNA, with a quality-control report after every cleaning step. The pipeline stops at the assembly. 

## Workflow

| Step | Tool | Output folder |
|---|---|---|
| 1. Quality check of raw reads | FastQC + MultiQC | `01_qc/` |
| 2. Adapter and quality trimming | fastp | `02_trimmed/` |
| 3. Quality check after trimming | FastQC + MultiQC | `03_qc_trimmed/` |
| 4. Removal of contaminants | Kraken2 | `04_kraken2/` |
| 5. Quality check after decontamination | FastQC + MultiQC | `05_qc_decontam/` |
| 6. Removal of rRNA reads | SortMeRNA | `07_sortmerna/` |
| 7. *De novo* assembly | Trinity | `08_trinity/` |

Logs are written to `logs/<rule>/`.

### Software versions

Each step runs in its own conda environment (`workflow/envs/`), created automatically by Snakemake:

| Tool | Version |
|---|---|
| FastQC | 0.12.1 |
| MultiQC | 1.21 |
| fastp | 0.23.4 |
| Kraken2 | 2.1.2 |
| SortMeRNA | 4.3.7 |
| Trinity | 2.15.2 |

The pipeline was developed with **Snakemake 9.3.3**.

## Requirements

- **Snakemake** (≥ 9) and **conda** (or **mamba**)
- A **Kraken2 database** with the groups you want to remove (in our setup: archaea, bacteria, human, plasmid, UniVec_Core, viral, protozoa, fungi and plants)
- A **SortMeRNA rRNA reference** in FASTA format (e.g. `smr_v4.3_default_db.fasta`, distributed with SortMeRNA)
- Enough memory for Kraken2 and Trinity: each job is set to 250 GB

## Getting started

```bash
git clone https://github.com/<your-username>/denovo-snakeseq.git my_project
cd my_project
mkdir 00_rawreads
# copy or link your reads into 00_rawreads/, then edit config/config.yaml
```

Each dataset is processed in its own copy of the pipeline:

```
my_project/
├── 00_rawreads/ # <<< input reads
│   ├── sampleA_1.fastq.gz
│   ├── sampleA_2.fastq.gz
│   ├── sampleB_1.fastq.gz
│   └── sampleB_2.fastq.gz
├── config/
│   └── config.yaml
└── workflow/
    ├── Snakefile
    └── envs/
```

### Input naming

Reads must be **paired-end**, gzipped, and named `<sample>_1.fastq.gz` / `<sample>_2.fastq.gz`. Samples are detected automatically from the `_1` files. Keep only read files in `00_rawreads/`.

## Configuration

All dataset- and server-specific settings are in `config/config.yaml`:

```yaml
raw_dir: "00_rawreads"
kraken2_db: "/path/to/kraken2_db/" # <<< folder with kraken2 database
sortmerna_db: "/path/to/smr_v4.3_default_db.fasta" # <<< FASTA file for SortMeRNA
strandedness: "RF" # <<< "RF", "FR" or "unstranded"
```

`strandedness` sets the Trinity `--SS_lib_type` option: `RF` for dUTP-based kits (e.g. Illumina TruSeq Stranded mRNA), `FR` for ligation-based kits, `unstranded` to omit the option. **Check it empirically for every new dataset**: a wrong value raises no error, but produces a worse assembly. All samples in one project must share the same library type.

## Running the pipeline

From the project folder, always start with a dry run:

```bash
snakemake -n -p
```

Check the job counts in `Job stats` and the printed commands. Then run it inside `screen`:

```bash
snakemake --use-conda --cores 48 --resources mem_mb=550000 -k
```

- `--resources mem_mb=...` declares the available memory, so that Snakemake never starts more memory-heavy jobs than the machine can hold.
- `-k` (`--keep-going`) lets independent samples continue if a job fails.
- With fewer cores, Snakemake scales down the threads of each job. To run two Trinity jobs in parallel on 24 cores, add `--set-threads trinity=12`.

The first run creates the conda environments, which takes a few minutes.

## Reruns and adding samples

- Adding a new sample to `00_rawreads/` and relaunching processes **only the new sample** (plus the MultiQC reports).
- !Snakemake reruns a step, and everything downstream of it, whenever its shell command, params, environment, or input files change. This includes config values used by the rules (database paths, `strandedness`).

## Output

For each sample:
- `08_trinity/<sample>_trinity.Trinity.fasta`: the assembled transcriptome
- `08_trinity/<sample>_trinity.Trinity.fasta.gene_trans_map`: the gene-to-transcript map

Quality reports are in `01_qc/multiqc/`, `03_qc_trimmed/multiqc/` and `05_qc_decontam/multiqc/`, and Kraken2 classification reports in `04_kraken2/<sample>_kraken2_report.txt`.

## Author

**Oscar Wallnoefer**, University of Bologna

If you use this pipeline, please cite this repository and the tools it relies on: FastQC, MultiQC, fastp, Kraken2, SortMeRNA, Trinity and Snakemake.

## License

This project is released under the [MIT License](LICENSE).
