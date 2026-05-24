FROM eclipse-temurin:21-jre-noble AS fetcher

ARG SNPEFF_VERSION=5.4c
ARG SNPEFF_ARCHIVE=snpEff_v5_4c_core.zip
ARG SNPEFF_SHA256=3b06a1e1f939e7ebd5433387f088c1d3d1e0a7d472d63f39161b1fe9f00adf33

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      unzip; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl \
      --fail \
      --location \
      --show-error \
      --retry 5 \
      --retry-delay 2 \
      --retry-all-errors \
      -o "${SNPEFF_ARCHIVE}" \
      "https://snpeff-public.s3.amazonaws.com/versions/${SNPEFF_ARCHIVE}"; \
    echo "${SNPEFF_SHA256}  ${SNPEFF_ARCHIVE}" | sha256sum -c -; \
    unzip -q "${SNPEFF_ARCHIVE}" -d /opt; \
    mv /opt/snpEff /opt/snpeff; \
    test -s /opt/snpeff/snpEff.jar; \
    test -s /opt/snpeff/SnpSift.jar; \
    test -s /opt/snpeff/snpEff.config; \
    test -s /opt/snpeff/LICENSE.md; \
    grep -F "MIT" /opt/snpeff/LICENSE.md >/dev/null

FROM eclipse-temurin:21-jre-noble

LABEL maintainer="taffish@163.com"

ARG SNPEFF_VERSION=5.4c

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      gzip \
      unzip; \
    rm -rf /var/lib/apt/lists/*

COPY --from=fetcher /opt/snpeff /opt/snpeff
COPY docker/snpEff /usr/local/bin/snpEff
COPY docker/SnpSift /usr/local/bin/SnpSift

ENV SNPEFF_HOME=/opt/snpeff
ENV PATH=/usr/local/bin:/opt/snpeff/exec:${PATH}

RUN set -eux; \
    chmod 0755 /opt/snpeff/scripts/snpEff /opt/snpeff/scripts/snpSift /opt/snpeff/exec/snpeff /opt/snpeff/exec/snpsift /usr/local/bin/snpEff /usr/local/bin/SnpSift; \
    ln -sf /usr/local/bin/snpEff /usr/local/bin/snpeff; \
    ln -sf /usr/local/bin/SnpSift /usr/local/bin/snpSift; \
    ln -sf /usr/local/bin/SnpSift /usr/local/bin/snpsift; \
    command -v java >/dev/null; \
    command -v bash >/dev/null; \
    command -v snpEff >/dev/null; \
    command -v snpeff >/dev/null; \
    command -v snpSift >/dev/null; \
    command -v SnpSift >/dev/null; \
    java -version 2>&1 | grep -F "21" >/dev/null; \
    snpEff -Xmx512m -version 2>&1 | grep -F "SnpEff" >/dev/null; \
    snpEff -Xmx512m -version 2>&1 | grep -F "${SNPEFF_VERSION}" >/dev/null; \
    snpEff -Xmx512m -h 2>&1 | grep -F "Available commands:" >/dev/null; \
    SnpSift filter -h 2>&1 | grep -F "SnpSift version ${SNPEFF_VERSION}" >/dev/null; \
    tmp=/tmp/snpeff-check; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    SnpSift filter '( QUAL >= 20 )' /opt/snpeff/examples/test.vcf > "${tmp}/filtered.vcf" 2>"${tmp}/filter.log"; \
    test -s "${tmp}/filtered.vcf"; \
    grep -F '##SnpSiftVersion="SnpSift 5.4c' "${tmp}/filtered.vcf" >/dev/null; \
    grep -F '10469' "${tmp}/filtered.vcf" >/dev/null; \
    SnpSift extractFields /opt/snpeff/examples/test.ann.vcf CHROM POS REF ALT 'ANN[*].EFFECT' > "${tmp}/fields.tsv" 2>"${tmp}/extract.log"; \
    test -s "${tmp}/fields.tsv"; \
    grep -F "CHROM" "${tmp}/fields.tsv" >/dev/null; \
    grep -F "upstream_gene_variant" "${tmp}/fields.tsv" >/dev/null; \
    rm -rf "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=snpeff
