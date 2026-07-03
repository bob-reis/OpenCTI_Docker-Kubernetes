FROM python:3.12-alpine
ENV CONNECTOR_TYPE=INTERNAL_ENRICHMENT

WORKDIR /opt/opencti-yara

COPY fontes/connectors/internal-enrichment/yara/src/ .

# requirements.txt pulls connectors-sdk (pinned to pycti==7.x), which is
# incompatible with the platform (6.2.1): pycti 7.x's registration query breaks
# against the 6.2.1 GraphQL schema. pycti 6.2.1-6.2.5 lack the pycti.Channel
# class connectors-sdk imports; pycti>=6.2.8 has it and matches the platform's
# GraphQL schema (ping works). pydantic must be bumped for connectors-sdk's
# ModelWrapValidatorHandler import; pycti is reinstalled with --no-deps
# afterward so it doesn't downgrade pydantic back to its own ~=2.8.2 pin.
RUN apk update && apk upgrade && \
    apk --no-cache add gcc git build-base libmagic libffi-dev yara && \
    pip3 install --no-cache-dir -r requirements.txt && \
    pip3 install --no-cache-dir "pydantic>=2.10,<3" && \
    pip3 install --no-cache-dir --no-deps "pycti==6.2.8" && \
    apk del git build-base

CMD ["python", "main.py"]
