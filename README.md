# snpeff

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

## What Is Packaged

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

## Databases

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

## Memory

The container launchers accept Java memory options such as `-Xmx8g` and pass
them to the JVM:

```sh
taf-snpeff snpEff -Xmx8g ann GRCh37.75 variants.vcf > variants.ann.vcf
taf-snpeff SnpSift -Xmx4g filter 'QUAL\>=20' variants.vcf > pass.vcf
```

You can also use `JAVA_TOOL_OPTIONS` for site-specific JVM settings.

## Platform

The image is built for native `linux/amd64` and `linux/arm64`. SnpEff and
SnpSift are Java tools and run on Java 21 or later.

## Boundaries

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

## Upstream

- homepage: <https://pcingola.github.io/SnpEff/>
- repository: <https://github.com/pcingola/SnpEff>
- tag: <https://github.com/pcingola/SnpEff/tree/v5.4c>
- download: <https://snpeff-public.s3.amazonaws.com/versions/snpEff_v5_4c_core.zip>
- upstream license: MIT

If you use SnpEff or SnpSift in academic work, cite the upstream papers:

- Cingolani et al. 2012, SnpEff, doi: `10.4161/fly.19695`, PMID: `22728672`
- Cingolani et al. 2012, SnpSift, doi: `10.3389/fgene.2012.00035`, PMID: `22435069`
