FROM php:8.3-cli

# Install wasmtime — required by the lpdfio/lpdf package to run the WASI binary.
# The version is fixed: without one, the install script asks the GitHub API for
# the latest release, and the build fails when GitHub refuses that call.
ARG WASMTIME_VERSION=v48.0.2

RUN apt-get update && apt-get install -y --no-install-recommends curl xz-utils unzip \
    && curl -sSf https://wasmtime.dev/install.sh | bash -s -- --version "$WASMTIME_VERSION" \
    && mv /root/.wasmtime/bin/wasmtime /usr/local/bin/wasmtime \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN curl -sS https://getcomposer.org/installer \
    | php -- --install-dir=/usr/local/bin --filename=composer

WORKDIR /demo

COPY php/composer.json ./
RUN composer install --no-interaction

COPY php/demo.php ./
COPY examples/ /examples/

# Usage (from the repo root):
#   docker build -f php/Dockerfile -t lpdf-php-demo .
#   docker run --rm -v ./out:/out lpdf-php-demo /out/output.pdf


ENTRYPOINT ["php", "demo.php"]
