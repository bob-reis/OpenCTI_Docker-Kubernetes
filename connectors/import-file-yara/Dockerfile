FROM python:3.12-alpine
ENV CONNECTOR_TYPE=INTERNAL_IMPORT_FILE

WORKDIR /opt/opencti-connector-import-file-yara

COPY fontes/connectors/internal-import-file/import-file-yara/src/ .
COPY fontes/connectors/internal-import-file/import-file-yara/entrypoint.sh /entrypoint.sh

RUN apk --no-cache add git build-base libmagic libffi-dev libxml2-dev libxslt-dev gfortran musl-dev g++ openblas openblas-dev && \
    pip3 install --no-cache-dir -r requirements.txt && \
    pip3 install --no-cache-dir "pycti==6.2.1" && \
    apk del git build-base gfortran musl-dev g++ openblas-dev && \
    chmod +x /entrypoint.sh && chmod -R 0777 /opt/opencti-connector-import-file-yara

ENV HOME=/opt/opencti-connector-import-file-yara
ENTRYPOINT ["/entrypoint.sh"]
