# The builder and runtime share the same nginx binary version and libc.
ARG NGINX_TAG
FROM docker.io/golang:1.26 AS go-toolchain
FROM docker.io/nginx:${NGINX_TAG} AS nginx-base
FROM nginx-base AS builder

COPY --from=go-toolchain /usr/local/go /usr/local/go
ENV PATH="/usr/local/go/bin:${PATH}"

ARG CORAZA_NGINX_VERSION=v0.23.0
ARG LIBCORAZA_VERSION=v1.8.0
ARG CRS_VERSION=v4.30.0
ARG HEADERS_MORE_VERSION=v0.34

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    autoconf automake build-essential ca-certificates curl libtool \
    libpcre2-dev pkg-config zlib1g-dev \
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
RUN mkdir coraza-nginx \
    && curl -fsSL "https://codeload.github.com/corazawaf/coraza-nginx/tar.gz/refs/tags/${CORAZA_NGINX_VERSION}" -o /tmp/connector.tar.gz \
    && tar -xzf /tmp/connector.tar.gz -C coraza-nginx --strip-components=1 \
    && mkdir headers-more \
    && curl -fsSL "https://codeload.github.com/openresty/headers-more-nginx-module/tar.gz/refs/tags/${HEADERS_MORE_VERSION}" -o /tmp/headers-more.tar.gz \
    && tar -xzf /tmp/headers-more.tar.gz -C headers-more --strip-components=1 \
    && curl -fsSL "https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz" -o /tmp/nginx.tar.gz \
    && tar -xzf /tmp/nginx.tar.gz \
    && cd "nginx-${NGINX_VERSION}" \
    && ./configure --with-compat --with-cc-opt="-Wno-unused-function" \
    --add-dynamic-module=/usr/src/coraza-nginx \
    --add-dynamic-module=/usr/src/headers-more \
    && make -j2 modules \
    && install -Dm755 objs/ngx_http_coraza_module.so /out/modules/ngx_http_coraza_module.so \
    && install -Dm755 objs/ngx_http_headers_more_filter_module.so /out/modules/ngx_http_headers_more_filter_module.so

RUN mkdir -p /out/owasp-crs \
    && curl -fsSL "https://codeload.github.com/coreruleset/coreruleset/tar.gz/refs/tags/${CRS_VERSION}" -o /tmp/crs.tar.gz \
    && tar -xzf /tmp/crs.tar.gz -C /out/owasp-crs --strip-components=1 \
    && cp /out/owasp-crs/crs-setup.conf.example /out/owasp-crs/crs-setup.conf

FROM nginx-base AS runtime
RUN apt-get update && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && curl -fsSL https://github.com/nginx/nginx-prometheus-exporter/releases/download/v1.5.3/nginx-prometheus-exporter_1.5.3_linux_amd64.tar.gz -o /tmp/nginx-prometheus-exporter.tar.gz \
    && tar -xzf /tmp/nginx-prometheus-exporter.tar.gz -C /tmp \
    && install -m 0755 /tmp/nginx-prometheus-exporter /usr/local/bin/nginx-prometheus-exporter \
    && rm -f /tmp/nginx-prometheus-exporter /tmp/nginx-prometheus-exporter.tar.gz \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
COPY --chmod=0755 nginx-prometheus-exporter.sh /docker-entrypoint.d/nginx-prometheus-exporter.sh
COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=builder /out/lib/libcoraza.so /usr/local/lib/libcoraza.so
COPY --from=builder /out/modules/ngx_http_coraza_module.so /usr/lib/nginx/modules/ngx_http_coraza_module.so
COPY --from=builder /out/modules/ngx_http_headers_more_filter_module.so /usr/lib/nginx/modules/ngx_http_headers_more_filter_module.so
COPY --from=builder /out/coraza /opt/coraza
COPY --from=builder /out/owasp-crs /etc/nginx/owasp-crs
RUN ldconfig \
    && install -d -o nginx -g nginx -m 700 /var/lib/coraza \
    && install -d -o nginx -g nginx -m 750 /var/log/coraza
