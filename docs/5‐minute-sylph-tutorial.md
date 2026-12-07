## 5 minute tutorial: sylph concepts

This tutorial uses the small test files in sylph's repository to introduce sylph's main concepts: **sketching**, **containment ANI**, and **querying vs profiling**. To profile a real metagenome, see the [GTDB tutorial](taxonomic-profiling-tutorial.md).

### 1. Sketching

After [installing sylph](install+quickstart.md), clone the repository and run the following.

```sh 
git clone https://github.com/bluenote-1577/sylph
cd sylph

# sketch reads and genomes. fastq -> samples, fasta -> genomes
sylph sketch test_files/o157_reads.fastq.gz test_files/e.coli*.fasta.gz -o database
```

"Sketching" is equivalent to "indexing". sylph only keeps a small subset of k-mers (about 1 in 200 by default, the `-c` parameter), so sketches are small and fast to compare. There are two types of files:

- **FASTQ files** are treated as **samples** and turn into `*.sylsp` (here, `o157_reads.fastq.gz.sylsp`)
- **FASTA files** are treated as **genomes** and are combined into one `*.syldb` database (here, `database.syldb`)
- For other options, such as paired-end reads, see the [cookbook](sylph-cookbook.md)

### 2. Querying: containment ANI

```sh
sylph query database.syldb o157_reads.fastq.gz.sylsp
```

`o157_reads.fastq.gz` is a "metagenomic sample" containing only E. coli O157 with 1x coverage and 95% identity reads (i.e. 5% error). We query it against the database of three E. coli genomes:

```sh
Sample_file	Genome_file	Adjusted_ANI	Eff_cov	ANI_5-95_percentile	Eff_lambda	Lambda_5-95_percentile	Median_cov	Mean_cov_geq1	Containment_ind	Naive_ANI	Contig_name
test_files/o157_reads.fastq.gz	test_files/e.coli-o157.fasta.gz	99.79	0.360	99.64-99.95	0.360	0.34-0.38	1	1.187	6208/21899	96.02	NZ_CP017438.1 Escherichia coli O157:H7 strain 2159 chromosome, complete genome
test_files/o157_reads.fastq.gz	test_files/e.coli-EC590.fasta.gz	98.32	0.319	98.05-98.58	0.319	0.29-0.35	1	1.172	3122/19330	94.29	NZ_CP016182.2 Escherichia coli strain EC590 chromosome, complete genome
test_files/o157_reads.fastq.gz	test_files/e.coli-K12.fasta.gz	98.22	0.327	97.91-98.47	0.327	0.30-0.36	1	1.171	3114/19485	94.26	NC_007779.1 Escherichia coli str. K-12 substr. W3110, complete sequence
```

In sylph, ANI means **containment ANI**: "what is the highest ANI between the genomes in my sample and the reference genome?" See [here](Output-format.md) for a detailed output explanation.

- `Adjusted_ANI` is sylph's coverage-adjusted ANI.
- `Naive_ANI` is what you would approximately get without sylph's statistical adjustment (i.e. if you used Mash or Sourmash).

Here's how they compare to the true ANIs (computed by [skani](https://github.com/bluenote-1577/skani)) between each genome and O157:

| Genome | True ANI to O157 | Adjusted_ANI | Naive_ANI |
|--------|------------------|--------------|-----------|
| e.coli-o157 | 100.00 | 99.79 | 96.02 |
| e.coli-EC590 | 98.14 | 98.32 | 94.29 |
| e.coli-K12 | 98.09 | 98.22 | 94.26 |

The reads are only 1x coverage: **methods like mash screen and sourmash give biased ANI when coverage is low**. sylph's estimates are much closer.

Also notice that `Eff_cov` is smaller than 1x. **This is because Eff_cov takes into account sequencing error**: sequencing errors invalidate k-mers and reduce k-mer based coverage. You can estimate the true coverage with `-u`; see the [cookbook](sylph-cookbook.md#estimating-percentage-of-unknown-reads-in-database).

### 3. Profiling vs querying

All three E. coli genomes had a high ANI above, but only one E. coli genome is present in the sample. `sylph query` is not a **profiler**. It does not tell you **which genomes are present or their abundances**, just **how similar** each reference genome is to your metagenome.

To remove this redundancy, use `sylph profile` instead:

```sh
sylph profile database.syldb o157_reads.fastq.gz.sylsp
```

```sh
Sample_file	Genome_file	Taxonomic_abundance	Sequence_abundance	Adjusted_ANI	Eff_cov	ANI_5-95_percentile	Eff_lambda	Lambda_5-95_percentile	Median_cov	Mean_cov_geq1	Containment_ind	Naive_ANI	kmers_reassigned	Contig_name
test_files/o157_reads.fastq.gz	test_files/e.coli-o157.fasta.gz	100.0000	100.0000	99.79	0.360	99.64-99.95	0.360	0.34-0.38	1	1.187	6208/21899	96.02	0	NZ_CP017438.1 Escherichia coli O157:H7 strain 2159 chromosome, complete genome
```

- `sylph profile` reassigns k-mers shared between genomes to the genome with the highest ANI. EC590 and K12 lose their shared k-mers to O157 and are no longer detected.
- The new `Taxonomic_abundance` and `Sequence_abundance` columns give relative abundances as a percentage. See [Sun et al., 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8184642/) for how taxonomic and sequence abundance differ.

!!! note 
    This is a simple example with multiple *strains* of a single *species*. For real metagenomes, we advise **using databases that are dereplicated at the species level**. 

    Our [pre-built databases](pre‐built-databases.md) are all dereplicated at the species level. 

### 4. Profiling without sketching

Sketching first is optional. Raw fasta/fastq files also work, and sylph sketches them on the fly:

```sh
sylph profile test_files/e.coli*.fasta.gz test_files/o157_reads.fastq.gz
```

Sketching first is better if you reuse the same reads or database many times.

### Next: real profiling against a database

See the [tutorial here](taxonomic-profiling-tutorial.md) to learn how to profile against the GTDB database, an actual database of ~200,000 prokaryotic genomes.
