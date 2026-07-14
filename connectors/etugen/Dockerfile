FROM python:3.11-alpine
ENV CONNECTOR_TYPE=EXTERNAL_IMPORT

WORKDIR /opt/etugen

COPY fontes/connectors/external-import/etugen/src/ .
COPY fontes/connectors/external-import/etugen/entrypoint.sh /entrypoint.sh

RUN apk --no-cache add libmagic libffi libxml2 libxslt && \
    apk --no-cache add --virtual .build-deps build-base libffi-dev libxml2-dev libxslt-dev && \
    pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir -r requirements.txt && \
    apk del .build-deps && \
    chmod +x /entrypoint.sh

ENTRYPOINT ["sh", "/entrypoint.sh"]
