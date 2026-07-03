FROM python:3.12-alpine
ENV CONNECTOR_TYPE=EXTERNAL_IMPORT

WORKDIR /opt/opencti-connector-crtsh

COPY fontes/connectors/external-import/crtsh/src/ .
COPY fontes/connectors/external-import/crtsh/entrypoint.sh /entrypoint.sh

RUN apk --no-cache add git build-base libmagic libffi-dev && \
    pip3 install --no-cache-dir -r requirements.txt && \
    pip3 install --no-cache-dir "pycti==6.2.1" && \
    apk del git build-base && \
    chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
