# The builder and runtime share the same nginx binary version and libc.
ARG NGINX_TAG
FROM docker.io/golang:1.27 AS go-toolchain
FROM docker.io/nginx:${NGINX_TAG} AS nginx-base
FROM nginx-base AS builder

COPY --from=go-toolchain /usr/local/go /usr/local/go
ENV PATH="/usr/local/go/bin:${PATH}"

ARG CORAZA_NGINX_VERSION=v0.23.0
ARG LIBCORAZA_VERSION=v1.8.0
ARG CRS_VERSION=v4.31.0
ARG HEADERS_MORE_VERSION=v0.40

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    autoconf automake build-essential ca-certificates curl libtool pkg-config \
    patch make wget git devscripts debhelper dpkg-dev quilt lsb-release \
    libxml2-utils xsltproc equivs libparse-recdescent-perl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/libcoraza
RUN curl -fsSL "https://codeload.github.com/corazawaf/libcoraza/tar.gz/refs/tags/${LIBCORAZA_VERSION}" -o /tmp/libcoraza.tar.gz \
    && tar -xzf /tmp/libcoraza.tar.gz --strip-components=1 \
    && ./build.sh \
    && ./configure \
    && make -j2 coraza/coraza.h libcoraza.so \
    && install -Dm755 libcoraza.so /out/lib/libcoraza.so \
    && install -Dm644 coraza/coraza.h /usr/local/include/coraza/coraza.h \
    && mkdir -p /out/coraza \
    && cp "$(go list -m -f '{{.Dir}}' github.com/corazawaf/coraza/v3)/coraza.conf-recommended" /out/coraza/coraza.conf-recommended

WORKDIR /usr/src
# Use the same pkg-oss helper as nginx/docker-nginx/modules.
# Build both pinned sources as custom modules instead of using pkg-oss versions.
# Only binary packages are needed; Coraza's binary fuzz corpus prevents source packaging.
RUN printf '%s\n' 'DEBUILD_DPKG_BUILDPACKAGE_OPTS="-b"' > /etc/devscripts.conf \
    && git clone --depth 1 --branch "${NGINX_VERSION}-${PKG_RELEASE%%~*}" https://github.com/nginx/pkg-oss.git /pkg-oss \
    && mkdir -p /tmp/packages \
    && MODULE_CC_OPT_coraza=-Wno-unused-function MODULE_CC_OPT_DEBUG_coraza=-Wno-unused-function \
    /pkg-oss/build_module.sh -v "${NGINX_VERSION}" -y -o /tmp/packages \
    -n coraza -V "${CORAZA_NGINX_VERSION#v}" \
    "https://codeload.github.com/corazawaf/coraza-nginx/tar.gz/refs/tags/${CORAZA_NGINX_VERSION}" \
    && /pkg-oss/build_module.sh -v "${NGINX_VERSION}" -y -o /tmp/packages \
    -n headersmore -V "${HEADERS_MORE_VERSION#v}" \
    "https://codeload.github.com/openresty/headers-more-nginx-module/tar.gz/refs/tags/${HEADERS_MORE_VERSION}"

RUN mkdir -p /out/owasp-crs \
    && curl -fsSL "https://codeload.github.com/coreruleset/coreruleset/tar.gz/refs/tags/${CRS_VERSION}" -o /tmp/crs.tar.gz \
    && tar -xzf /tmp/crs.tar.gz -C /out/owasp-crs --strip-components=1 \
    && cp /out/owasp-crs/crs-setup.conf.example /out/owasp-crs/crs-setup.conf

FROM nginx-base AS runtime
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && curl -fsSL https://github.com/nginx/nginx-prometheus-exporter/releases/download/v1.5.4/nginx-prometheus-exporter_1.5.4_linux_amd64.tar.gz -o /tmp/nginx-prometheus-exporter.tar.gz \
    && tar -xzf /tmp/nginx-prometheus-exporter.tar.gz -C /tmp \
    && install -m 0755 /tmp/nginx-prometheus-exporter /usr/local/bin/nginx-prometheus-exporter \
    && rm -f /tmp/nginx-prometheus-exporter /tmp/nginx-prometheus-exporter.tar.gz \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
COPY --chmod=0755 nginx-prometheus-exporter.sh /docker-entrypoint.d/nginx-prometheus-exporter.sh
COPY nginx.conf /etc/nginx/nginx.conf
# Coraza dlopen's this library; the module package cannot infer this dependency.
COPY --from=builder /out/lib/libcoraza.so /usr/local/lib/libcoraza.so
COPY --from=builder /out/coraza /opt/coraza
COPY --from=builder /out/owasp-crs /etc/nginx/owasp-crs
RUN --mount=type=bind,target=/tmp/packages,source=/tmp/packages,from=builder \
    apt-get update \
    && apt-get install -y --no-install-recommends \
    /tmp/packages/nginx-module-coraza_${NGINX_VERSION}*.deb \
    /tmp/packages/nginx-module-headersmore_${NGINX_VERSION}*.deb \
    && rm -rf /var/lib/apt/lists/* \
    && ldconfig \
    && install -d -o nginx -g nginx -m 700 /var/lib/coraza \
    && install -d -o nginx -g nginx -m 750 /var/log/coraza \
    && nginx -t
