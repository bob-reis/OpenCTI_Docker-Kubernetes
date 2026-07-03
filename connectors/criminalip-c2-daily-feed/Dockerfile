FROM python:3.11-alpine
ENV CONNECTOR_TYPE=EXTERNAL_IMPORT

WORKDIR /opt/criminalip-c2-daily-feed

COPY fontes/connectors/external-import/criminalip-c2-daily-feed/src/ .
COPY fontes/connectors/external-import/criminalip-c2-daily-feed/entrypoint.sh /entrypoint.sh

RUN apk --no-cache add libmagic libffi libxml2 libxslt && \
    apk --no-cache add --virtual .build-deps build-base libffi-dev libxml2-dev libxslt-dev && \
    pip3 install --no-cache-dir --upgrade pip && \
    pip3 install --no-cache-dir pycti==6.2.1 pycountry==24.6.1 PyYAML==6.0.2 && \
    apk del .build-deps && \
    chmod +x /entrypoint.sh

ENTRYPOINT ["sh", "/entrypoint.sh"]
