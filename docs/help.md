taf-snpeff 5.4c-r1

TAFFISH wrapper for SnpEff and SnpSift 5.4c, the Java toolkit for genetic
variant annotation, effect prediction, VCF filtering, and annotated VCF
manipulation.

Usage:
  taf-snpeff --help
  taf-snpeff --version
  taf-snpeff -- -h
  taf-snpeff -- -version
  taf-snpeff snpEff ann GENOME variants.vcf > variants.ann.vcf
  taf-snpeff SnpSift filter 'QUAL\>=20' variants.vcf > filtered.vcf
  taf-snpeff --compile

Wrapper options:
  --help        Show this TAFFISH help text.
  --version     Show the TAFFISH package version.
  --compile     Print the generated wrapper script.
  --            Stop parsing TAFFISH options and pass the rest to the
                default upstream snpEff command.

Default upstream command:
  The default command is snpEff. Use -- mainly for option-leading upstream
  arguments:

    taf-snpeff -- -h
    taf-snpeff -- -version
    taf-snpeff -- -Xmx8g -h

Command mode:
  Command mode is enabled. SnpEff subcommands and genome names are regular
  non-option arguments, so prefer explicit command-mode calls:

    taf-snpeff snpEff -h
    taf-snpeff snpEff -version
    taf-snpeff snpEff ann GRCh37.75 variants.vcf > variants.ann.vcf
    taf-snpeff snpEff -Xmx8g ann GRCh38.mane.1.0.ensembl variants.vcf > out.vcf
    taf-snpeff SnpSift filter 'QUAL\>=20' variants.vcf > pass.vcf

  Convenience aliases snpeff, snpSift, SnpSift, and snpsift are also present.

Common workflows:
  List available SnpEff databases:
    taf-snpeff snpEff databases > snpeff-databases.tsv

  Download a database into a persistent host directory:
    mkdir -p snpeff-data
    taf-snpeff snpEff -dataDir "$PWD/snpeff-data" download GRCh37.75

  Annotate variants using that persistent database:
    taf-snpeff snpEff -dataDir "$PWD/snpeff-data" ann GRCh37.75 variants.vcf > variants.ann.vcf

  Filter variants with SnpSift:
    taf-snpeff SnpSift filter 'QUAL\>=20' variants.ann.vcf > pass.vcf

  Extract ANN fields:
    taf-snpeff SnpSift extractFields variants.ann.vcf CHROM POS REF ALT 'ANN[*].EFFECT' > effects.tsv

Packaged commands:
  snpEff, snpeff     Container launcher for upstream snpEff.jar.
  snpSift, SnpSift,
  snpsift            Container launcher for upstream SnpSift.jar.
  java               Java 21 runtime.
  bash, curl, gzip,
  unzip              Runtime helpers for upstream scripts and database files.

Database notes:
  The core SnpEff ZIP does not include genome databases. Annotation commands
  need a downloaded, preinstalled, or custom-built database. Runtime database
  download needs network access; use -dataDir with a host directory if the
  database should persist after the container exits.

SnpSift expression notes:
  TAFFISH wrappers are shell generated. For inline SnpSift filter expressions,
  escape shell metacharacters such as >, <, (, ), &, and |, or put the
  expression in a file and use SnpSift filter -e expr.txt variants.vcf.

Platform:
  Native platforms are linux/amd64 and linux/arm64.

License:
  The TAFFISH app packaging is Apache-2.0. The packaged upstream SnpEff and
  SnpSift software is MIT-licensed. Downloaded databases or external annotation
  resources may have their own terms and are not bundled.

Boundaries:
  This app packages SnpEff/SnpSift core tools, Java 21, upstream config,
  examples, docs, scripts, and small jar launchers. It does not include SnpEff
  genome databases, dbNSFP, GWAS catalog files, custom genome annotations, PDB
  or AlphaFold data, Galaxy, GATK, bcftools, samtools, or VEP.
