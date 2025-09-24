# ============================
# Build stage - compilar extensões
# ============================
FROM postgres:17-bookworm AS builder

# Dependências para compilar extensões
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    build-essential \
    clang \
    curl \
    git \
    pkg-config \
    libssl-dev \
    ca-certificates \
    postgresql-server-dev-17 \
    && rm -rf /var/lib/apt/lists/*

# Instalar Rust
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:/usr/local/rustup/bin:$PATH

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y \
    && rustup default stable

# Instalar cargo-pgrx
ENV CARGO_PGRX_VERSION=0.16.0
RUN cargo install --force --locked cargo-pgrx@"${CARGO_PGRX_VERSION}"

# ============================
# Build pg_parquet
# ============================
WORKDIR /usr/src/pg_parquet
RUN git clone https://github.com/CrunchyData/pg_parquet.git . \
    && export PG_MAJOR=17 \
    && cargo pgrx init --pg"${PG_MAJOR}" $(which pg_config) \
    && cargo pgrx install --release --features pg"${PG_MAJOR}"

# ============================
# Build pg_cron
# ============================
WORKDIR /usr/src/pg_cron
RUN git clone https://github.com/citusdata/pg_cron.git . \
    && make \
    && make install

# ============================
# Runtime stage - imagem final otimizada
# ============================
FROM postgres:17-bookworm

LABEL maintainer="seu-email@exemplo.com"
LABEL version="17-pg_parquet_pg_cron"

# Copiar extensões compiladas do stage anterior
COPY --from=builder /usr/lib/postgresql/17/lib/pg_parquet.so /usr/lib/postgresql/17/lib/
COPY --from=builder /usr/lib/postgresql/17/lib/pg_cron.so /usr/lib/postgresql/17/lib/
COPY --from=builder /usr/share/postgresql/17/extension/pg_parquet* /usr/share/postgresql/17/extension/
COPY --from=builder /usr/share/postgresql/17/extension/pg_cron* /usr/share/postgresql/17/extension/

# Configuração: habilitar preload das duas extensões
RUN echo "shared_preload_libraries = 'pg_parquet,pg_cron'" >> /usr/share/postgresql/postgresql.conf.sample

EXPOSE 5432
CMD ["postgres"]
