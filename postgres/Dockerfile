FROM postgres:18

RUN apt update \
    && apt install -y postgresql-18-pgvector=0.8.7-2.pgdg13+1 \
    && rm -rf /var/lib/apt/lists/*
