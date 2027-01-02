# SnpEff

SnpEff annotates genetic variants with their predicted effects, and SnpSift filters the resulting VCF records.

SnpEff is developed by the [SnpEff project](https://pcingola.github.io/SnpEff/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `snpeff` · `5.4c-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/snpeff/5.4c-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/snpeff) and [GHCR](https://github.com/taffish/snpeff/pkgs/container/snpeff).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

SnpEff and SnpSift 5.4c share one launcher. Name the desired program after it.

- **Variant annotation** — `snpEff` is the default and `snpeff` is an alias. Genome databases are separate. The upstream download command needs network access.
- **VCF filtering and field extraction** — `SnpSift` also accepts the aliases `snpSift` and `snpsift`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install snpeff 5.4c-r1
```

## Data and Databases

<details>
<summary>Databases</summary>

SnpEff annotation requires a genome database. The core SnpEff distribution does
not include the thousands of downloadable genome databases, and this TAFFISH
app intentionally does not prebundle them.

For persistent databases, use a host directory mounted by TAFFISH and pass it as
SnpEff's data directory:

```sh
mkdir -p snpeff-data
taf-snpeff snpEff -dataDir "$PWD/snpeff-data" download GRCh37.75
taf-snpeff snpEff -dataDir "$PWD/snpeff-data" ann GRCh37.75 variants.vcf > variants.ann.vcf
```

Runtime database download requires network access. Offline or flow-oriented
runs should pre-populate the data directory or provide a custom database
explicitly. SnpSift filtering and field extraction do not require a SnpEff
genome database.

</details>

## Quick Start

Choose a fresh filename for this inventory. This lists databases without running annotation.

```sh
taf-snpeff-v5.4c-r1 snpEff databases > snpeff-databases.tsv
```

Read `snpeff-databases.tsv` to check the genome identifiers.

## Usage

Show TAFFISH wrapper help:

```sh
taf-snpeff --help
```

Show SnpEff upstream help and version:

```sh
taf-snpeff -- -h
taf-snpeff -- -version
taf-snpeff snpEff -h
taf-snpeff snpEff -version
```

Because command mode is enabled, SnpEff subcommands and genome names should be
run through the explicit upstream command:

```sh
taf-snpeff snpEff ann GRCh37.75 variants.vcf > variants.ann.vcf
taf-snpeff snpEff -Xmx8g ann GRCh38.mane.1.0.ensembl variants.vcf > variants.ann.vcf
taf-snpeff snpEff databases > snpeff-databases.tsv
```

Run SnpSift commands from the same app environment. When using inline filter
expressions through a TAFFISH wrapper, escape shell metacharacters such as `>`
or put the expression in a file and use `-e`.

```sh
taf-snpeff SnpSift filter 'QUAL\>=20' variants.ann.vcf > pass.vcf
taf-snpeff SnpSift extractFields variants.ann.vcf CHROM POS REF ALT 'ANN[*].EFFECT' > effects.tsv
taf-snpeff SnpSift vcfCheck variants.vcf
```

### Memory

The container launchers accept Java memory options such as `-Xmx8g` and pass
them to the JVM:

```sh
taf-snpeff snpEff -Xmx8g ann GRCh37.75 variants.vcf > variants.ann.vcf
taf-snpeff SnpSift -Xmx4g filter 'QUAL\>=20' variants.vcf > pass.vcf
```

You can also use `JAVA_TOOL_OPTIONS` for site-specific JVM settings.

### TAFFISH help

```sh
taf-snpeff-v5.4c-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/snpeff/5.4c-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

The database inventory is a TSV file of available genomes. Annotation uses a genome database and a VCF file. The examples save annotated or filtered records as VCF and selected fields as a separate TSV table.

## Technical Details

Release: [v5.4c-r1](https://github.com/taffish/snpeff/tree/v5.4c-r1) · [Package manifest](https://github.com/taffish/snpeff/blob/7435844b60397967464ad14e0f7be891bef0f7f1/taffish.toml) · Image: `ghcr.io/taffish/snpeff:5.4c-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for SnpEff and SnpSift 5.4c, the Java toolkit for genetic
variant annotation, effect prediction, VCF filtering, and annotated VCF
manipulation.

Package identity:

- name: `snpeff`
- command: `taf-snpeff`
- version: `5.4c-r1`
- kind: `tool`
- image: `ghcr.io/taffish/snpeff:5.4c-r1`
- upstream: SnpEff tag `v5.4c`
- runtime version: `SnpEff 5.4c (build 2026-02-23)` and `SnpSift 5.4c (build 2026-02-23)`
- app license: Apache-2.0
- upstream license: MIT

</details>

<details>
<summary>What Is Packaged</summary>

This app installs the official SnpEff 5.4c core ZIP from the SnpEff public S3
bucket and verifies its SHA256 checksum. The upstream ZIP bundles:

- `snpEff.jar`
- `SnpSift.jar`
- upstream `snpEff.config`
- upstream examples, Galaxy wrappers, scripts, docs, and Claude skill files

The container provides Java 21, the upstream jars, upstream package files, and
small TAFFISH container launchers that preserve `-Xmx` / `-D` JVM options while
passing ordinary SnpEff/SnpSift arguments unchanged. Convenience command aliases
are included:

- `snpEff`
- `snpeff`
- `snpSift`
- `SnpSift`
- `snpsift`
- `java`

</details>

<details>
<summary>Platform</summary>

The image is built for native `linux/amd64` and `linux/arm64`. SnpEff and
SnpSift are Java tools and run on Java 21 or later.

</details>

<details>
<summary>Boundaries</summary>

This app does not bundle genome databases, dbNSFP, GWAS catalog files, custom
reference genomes, GTF/GFF annotations for database building, PDB/AlphaFold
inputs, Galaxy itself, GATK, bcftools, samtools, or VEP. Commands that download
databases or external annotation resources need network access and a writable
data directory if results should persist after the container exits.

The TAFFISH app packaging files are Apache-2.0. The packaged upstream
SnpEff/SnpSift software is MIT-licensed. Downloaded genome databases or
external annotation resources may have their own terms and are not bundled in
this app.

Smoke tests validate Java 21, SnpEff/SnpSift version binding, launcher argument
preservation at container level, SnpEff help and configuration availability,
and real SnpSift VCF filter/extract workflows using the bundled example VCF
files. They do not download genome databases or perform large annotation
validation.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Upstream

- homepage: <https://pcingola.github.io/SnpEff/>
- repository: <https://github.com/pcingola/SnpEff>
- tag: <https://github.com/pcingola/SnpEff/tree/v5.4c>
- download: <https://snpeff-public.s3.amazonaws.com/versions/snpEff_v5_4c_core.zip>
- upstream license: MIT

If you use SnpEff or SnpSift in academic work, cite the upstream papers:

- Cingolani et al. 2012, SnpEff, doi: `10.4161/fly.19695`, PMID: `22728672`
- Cingolani et al. 2012, SnpSift, doi: `10.3389/fgene.2012.00035`, PMID: `22435069`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
