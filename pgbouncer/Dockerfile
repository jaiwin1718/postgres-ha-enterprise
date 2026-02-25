FROM edoburu/pgbouncer:latest

LABEL org.opencontainers.image.title="pgbouncer-ha"
LABEL org.opencontainers.image.version="1.0.0"

COPY pgbouncer.ini /etc/pgbouncer/pgbouncer.ini
COPY userlist.txt /etc/pgbouncer/userlist.txt