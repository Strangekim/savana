FROM postgres:16-alpine

ENV POSTGRES_DB=fms
ENV POSTGRES_USER=fms
ENV POSTGRES_PASSWORD=fms1234

COPY fms.sql /docker-entrypoint-initdb.d/01_schema.sql
COPY 02_seed.sql /docker-entrypoint-initdb.d/02_seed.sql
COPY 03_zones.sql /docker-entrypoint-initdb.d/03_zones.sql
