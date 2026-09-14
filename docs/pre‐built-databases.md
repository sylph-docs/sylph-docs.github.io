## Usage notes

Pre-sketched databases are available for download below. 

* Use the **Primary** links hosted at `http://faust.compbio.cs.cmu.edu` if possible. We provide mirrors on google cloud, but this costs us more money.
* See [Parameter Guide](#parameter-guide) below for algorithmic parameter information. 
* See [Database Descriptions](#database-descriptions) below for database information. 
* `.syl2db` (two-stage) databases **require sylph >= v1.0.0**

#### Example usage:

```sh
# download database
wget http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r232-c200-dbv2.syl2db

# profile against database
sylph profile gtdb-r232-c200-dbv2.syl2db -1 sample_R1.fq -2 sample_R2.fq  -t 30 > results.tsv
```

### Note on taxonomy usage:

Most of the databases have associated taxonomies that sylph can utilize. See [here for more information on taxonomy integration](sylph-tax.md).



# Databases (table scrolls to the right)

| Type | Name | Genomes | c-parameter | Size | Primary Download Link | Mirror | Notes |
|---------------|---------------|---------------|-------------|------|----------------------|--------|-------|
| **Prokaryotic (GTDB)** | GTDB r232 (latest) | 199,923 species | -c 200, two-stage | 19 GB | [gtdb-r232-c200-dbv2.syl2db](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r232-c200-dbv2.syl2db) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r232-c200-dbv2.syl2db) | `.syl2db`, requires sylph >= v1.0.0 |
| | GTDB r232  | 199,923 species | -c 200 | 24 GB | [gtdb-r232-c200-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r232-c200-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r232-c200-dbv1.syldb) | |
| | GTDB r232  | 199,923 species | -c 1000 | 4.9 GB | [gtdb-r232-c1000-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r232-c1000-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r232-c1000-dbv1.syldb) | |
| | GTDB r226 | 143,614 species | -c 200, two-stage | 14 GB | [gtdb-r226-c200-dbv2.syl2db](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r226-c200-dbv2.syl2db) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r226-c200-dbv2.syl2db) | `.syl2db`, requires sylph >= v1.0.0 |
| | GTDB r226 | 143,614 species | -c 200 | 18 GB | [gtdb-r226-c200-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r226-c200-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r226-c200-dbv1.syldb) | |
| | GTDB r226 | 143,614 species | -c 1000 | 3.7 GB | [gtdb-r226-c1000-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r226-c1000-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r226-c1000-dbv1.syldb) | |
| | GTDB r220 | 113,104 species | -c 200 | 13.1 GB | [gtdb-r220-c200-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r220-c200-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r220-c200-dbv1.syldb) | |
| | GTDB r220 | 113,104 species | -c 1000 | 2.6 GB | [gtdb-r220-c1000-dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/gtdb-r220-c1000-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/gtdb-r220-c1000-dbv1.syldb) | |
| | GTDB r214 | 85,202 species | -c 200 | 10 GB | [v0.3-c200-gtdb-r214.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/v0.3-c200-gtdb-r214.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/v0.3-c200-gtdb-r214.syldb) | |
| | GTDB r214 | 85,202 species | -c 1000 | 2 GB | [v0.3-c1000-gtdb-r214.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/v0.3-c1000-gtdb-r214.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/v0.3-c1000-gtdb-r214.syldb) | |
| **Prokaryotic (GlobDB)** | GlobDB r232 (latest) | 346,233 species | -c 200, two-stage  | 30 GB | [globdb_r232_sylph_v2_c200.syl2db](http://faust.compbio.cs.cmu.edu/sylph-stuff/globdb_r232_sylph_v2_c200.syl2db) | | `.syl2db`, requires sylph >= v1.0.0 |
| | GlobDB r232 | 346,233 species | -c 200 | 37.5 GB | See [the GlobDB website](https://globdb.org/index.php/home) | | Third-party database |
| | GlobDB r232 | 346,233 species | -c 1000 | 7.5 GB | See [the GlobDB website](https://globdb.org/index.php/home) | | Third-party database |
| | GlobDB r226 | 306,260 species | -c 200 | 32 GB | See [the GlobDB website](https://globdb.org/index.php/home) | | Third-party database |
| | GlobDB r226 | 306,260 species | -c 1000 | 6.5 GB | See [the GlobDB website](https://globdb.org/index.php/home) | | Third-party database |
| **Prokaryotic (Other)** | OceanDNA | 8,466 ocean MAGs | -c 200 | 800 MB | [OceanDNA-c200-v0.3.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/OceanDNA-c200-v0.3.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/OceanDNA-c200-v0.3.syldb) | |
| | SMAG | 21,077 soil MAGs | -c 200 | 2.5 GB | [SMAG-c200-v0.3.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/SMAG-c200-v0.3.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/SMAG-c200-v0.3.syldb) | |
| | UHGG v2.0.1 **(not dereplicated)**| 289,232 gut genomes | -c 200 | 26 GB | [uhgg_all_c200_v0.3.0.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/uhgg_all_c200_v0.3.0.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/uhgg_all_c200_v0.3.0.syldb) | Not dereplicated - do not use for profiling |
| **Viral** | UHGV | 171,338 gut vOTUs | -c 100 | 0.4 GB | [uhgv_c100_dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/uhgv_c100_dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/uhgv_c100_dbv1.syldb) | |
| | UHGV | 171,338 gut vOTUs | -c 200 | 0.2 GB | [uhgv_c200_dbv1.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/uhgv_c200_dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/uhgv_c200_dbv1.syldb) | |
| | IMG/VR4.1 | 2,917,516 viral genomes | -c 200 | 2 GB | [imgvr_c200_v0.3.0.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/imgvr_c200_v0.3.0.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/imgvr_c200_v0.3.0.syldb) | |
| **Eukaryotic** | RefSeq Fungi - latest | 661 genomes | -c 200 | 750 MB | [fungi-refseq-2025-10-11-c200-v0.3.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/fungi-refseq-2025-10-11-c200-dbv1.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/fungi-refseq-2025-10-11-c200-dbv1.syldb) | |
| | TARA Oceans | 713 eukaryotic MAGs/SAGs | -c 200 | 900 MB | [tara-eukmags-c200-v0.3.syldb](http://faust.compbio.cs.cmu.edu/sylph-stuff/tara-eukmags-c200-v0.3.syldb) | [mirror](https://storage.googleapis.com/sylph-stuff/tara-eukmags-c200-v0.3.syldb) | |

## Parameter Guide
- **-c 200**: More sensitive, larger file size
- **-c 1000**: More efficient, smaller file size, less sensitive
- **-c 100**: More sensitive but primarily for smaller genomes. 
- **`.syl2db` (Preferred)**: New two-stage database format for genomes > 200 kbp. Requires sylph >= v1.0.0. Even faster than `-c1000` while having the sensitivity of `-c200`. 

!!! note

    `-c 200` is used by default, so`-c 100` must be specified for sketching if using a database with -c 100. For example:
    
    ```sh
    # good
    sylph sketch reads.fq -c 100 -d c100_reads/
    sylph profile c100_database c100_reads/* 

    # the below does not work 
    # sylph sketch reads.fq -c 200 -d c200_reads/ # default
    # sylph profile c100_database c200_reads/* 
    ```


# Database descriptions 

## GTDB Databases

The [GTDB](https://gtdb.ecogenomic.org/) database is a high-quality, curated taxonomy and database for prokaryotes (archaea and bacteria). We take the dereplicated, species-representative genomes (one genome per species). 

**Available databases**:

- GTDB r232 database (199,923 species representative genomes) - April 18, 2026

- GTDB r226 database (143,614 species representative genomes) - April 16, 2025

- GTDB r220 database (113,104 species representative genomes) - April 24, 2024

- GTDB r214 database (85,202 species representative genomes) - April 28, 2023

## GlobDB - massive prokaryotic catalogue encompassing many other genome sets

[GlobDB](https://globdb.org/) is a catalogue of > 300,000 prokaryotic genomes/MAGs. Their database is dereplicated at ~96% ANI. GlobDB **encompasses 14 other large databases (including GTDB)**. The sylph database is hosted on their website. 

## Other prokaryotic databases

!!! tip

    GlobDB encompasses SMAG and OceanDNA. We **highly recommend using GlobDB if possible** over these databases.  

1. [OceanDNA](https://doi.org/10.1038/s41597-022-01392-5) catalogue of 8,466 ocean prokaryotic MAGs, `-c 200` (800 MB) 
2. [SMAG](https://www.nature.com/articles/s41467-023-43000-z) catalogue of 21,077 soil MAGs, `-c 200` (2.5 GB):
3. [UHGG v2.0.1](https://www.ebi.ac.uk/metagenomics/genome-catalogues/human-gut-v2-0-1) catalogue of 289,232 gut genomes. **Not dereplicated. Do not use for profiling.** `-c 200` (26 GB): 

## Viral databases

1. [Unified Human Gut Virome (UHGV) catalog](https://github.com/snayfach/UHGV) - (171,338 vOTUs from human gut)
    - Note: UHGV is more refined and has better taxonomic annotations than IMG/VR for human gut
2.  Pre-sketched IMG/VR4.1 database for high-confidence vOTU representatives (2,917,516 viral genomes). 

## Eukaryotic databases. 
1. 661 representative RefSeq fungi genomes (downloaded 2025-10-11), `-c 200` 
2. 713 TARA Oceans eukaryotic MAGs/SAGs from [Delmont et al.](https://doi.org/10.1016/j.xgen.2022.100123), `-c 200` 
