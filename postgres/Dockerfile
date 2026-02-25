FROM postgres:16

LABEL org.opencontainers.image.title="postgres-ha"
LABEL org.opencontainers.image.version="16.1.0"

COPY postgresql.conf /etc/postgresql/postgresql.conf
COPY pg_hba.conf /etc/postgresql/pg_hba.conf

ENV POSTGRES_INITDB_ARGS="--auth-host=scram-sha-256"

HEALTHCHECK --interval=10s --timeout=5s --retries=5 \
  CMD pg_isready -U postgres || exit 1