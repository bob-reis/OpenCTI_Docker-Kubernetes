# Deploy do OpenCTI no Kubernetes

Este repositório contém todos os arquivos necessários para configurar e implantar o OpenCTI em um cluster Kubernetes.

## Estrutura do Repositório

```plaintext
kube-opencti/
├── namespace.yaml
├── storageclass.yaml
├── kustomization.yaml
├── secrets/
│   ├── minio-secrets.yaml
│   ├── rabbitmq-secrets.yaml
│   └── opencti-secrets.yaml
├── pvc/
│   ├── redis-pvc.yaml
│   ├── elasticsearch-pvc.yaml
│   ├── minio-pvc.yaml
│   └── rabbitmq-pvc.yaml
├── deployments/
│   ├── redis-deployment.yaml
│   ├── elasticsearch-deployment.yaml
│   ├── minio-deployment.yaml
│   ├── rabbitmq-deployment.yaml
│   └── opencti-deployment.yaml
├── services/
|   ├── redis-service.yaml
|   ├── elasticsearch-service.yaml
|   ├── minio-service.yaml
|   ├── rabbitmq-service.yaml
|   └── opencti-service.yaml
└── connectors/
    ├── abuseipdb-connector-deployment.yaml
    ├── alienvault-connector-deployment.yaml
    ├── analysis-connector-deployment.yaml
    ├── cisa-connector-deployment.yaml
    ├── cuckoo-sandbox-connector-deployment.yaml
    ├── export-file-csv-connector.yaml
    ├── export-file-stix-connector.yaml
    ├── export-file-txt-connector.yaml
    ├── import-document-connector-deployment.yaml
    ├── import-file-stix-connector-deployment.yaml
    ├── malpedia-connector-deployment.yaml
    ├── malware-bazaar-connector-deployment.yaml
    ├── mitre-connector-deployment.yaml
    └── opencti-datasets-connector-deployment.yaml
```

## Pré-requisitos

- Cluster Kubernetes
- Kubectl instalado e configurado - [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
- uuidgen instalado

## Passos para o Deploy

1. Clone o repositório:
```bash
git clone git@ssh.dev.azure.com:v3/BobReis/OpenCTI/OpenCTI-Kubernetes
```

2. Configure os Secrets e fique atento para as trocas de senhas e tokens

`echo -n "seu email" | base64`

Adicione o resultado no arquivo secrets/opencti-secrets.yaml

`echo -n "sua senha" | base64`

Adicione o resultado no arquivo secrets/opencti-secrets.yaml

`uuidgen`

Anote o Token gerado

`echo -n "seu token" | base64`

Adicione o resultado no arquivo secrets/opencti-secrets.yaml

Da mesma forma, ajuste os usuarios e senhas dos secrets minio-secrets.yaml e rabbitmq-secrets.yaml

Tanto o conecter do Alienvault como o conetor do AbuseIPDB necessitam de uma chave de API, que deve ser adicionada nos arquivos de configuração do conector
secrets/alienvault-connector-secrets.yaml e secrets/abuseipdb-connector-secrets.yaml


3. Execute o kustomization:
    
```bash
kubectl apply -k .
```
4. Verifique a implementação:

```bash
kubectl get all -n lab-opencti
```

5. Acesse o OpenCTI no navegador:

```plaintext
http://<IP_DO_SERVICE_OPENCTI>:8080
```

## Deploy com Docker Compose

Esta opção sobe o OpenCTI sem Kubernetes, usando Docker Compose. Os containers usam
volumes Docker nomeados e `restart: unless-stopped`, então voltam automaticamente
quando o Docker iniciar após reboot da VM.

### Pré-requisitos Docker

- Docker instalado
- Docker Compose v2 instalado
- Serviço do Docker habilitado no boot da VM
- `vm.max_map_count` ajustado para o Elasticsearch

Configure o parâmetro do Elasticsearch no host:

```bash
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-opencti.conf
sudo sysctl --system
```

Garanta que o Docker inicia após reboot:

```bash
sudo systemctl enable --now docker
```

### Configuração

Crie seu arquivo `.env` a partir do exemplo:

```bash
cp .env.example .env
```

Edite o `.env` e troque, no mínimo:

- `OPENCTI_BASE_URL`: URL de acesso, por exemplo `http://IP_DA_VM:8080`
- `OPENCTI_ADMIN_EMAIL`
- `OPENCTI_ADMIN_PASSWORD`
- `OPENCTI_ADMIN_TOKEN`: gere com `uuidgen`
- `MINIO_ROOT_PASSWORD`
- `RABBITMQ_DEFAULT_PASS`

### Subir o OpenCTI

```bash
docker compose up -d
```

Verifique os containers:

```bash
docker compose ps
```

Acompanhe os logs:

```bash
docker compose logs -f opencti worker
```

Acesse diretamente pelo OpenCTI:

```plaintext
http://IP_DA_VM:8080
```

Se o proxy Nginx estiver ativo e o DNS apontar para a VM, acesse tambem:

```plaintext
https://opencti.yeslinux.com.br
```

### Proxy Nginx com Let's Encrypt

O `docker-compose.yml` tambem inclui Nginx em `443` e Certbot para emitir
certificado Let's Encrypt do dominio `opencti.yeslinux.com.br`.

O OpenCTI continua publicado na porta `8080`; o Nginx apenas faz proxy HTTPS
para o servico interno `opencti:8080`.

Antes de emitir o certificado, confirme:

- O DNS `opencti.yeslinux.com.br` aponta para o IP publico desta VM.
- A porta `443` esta liberada no firewall/security group.
- Nenhum outro servico esta usando a porta `443`.

Como a porta `80` fica bloqueada, use o desafio DNS-01. O Certbot vai mostrar
um registro TXT que deve ser criado no DNS do dominio antes da validacao:

```bash
docker compose --profile manual run --rm certbot certonly \
  --manual \
  --preferred-challenges dns \
  -d opencti.yeslinux.com.br \
  --email admin@yeslinux.com.br \
  --agree-tos \
  --no-eff-email

docker compose restart nginx opencti
```

Renovacao automatica com a porta `80` bloqueada exige DNS-01 automatizado por
API do provedor DNS. Sem isso, a renovacao deve ser feita manualmente antes do
certificado expirar. O certificado atual expira em `2026-09-12`.

### Reinicio automatico da VM

O Compose usa `restart: unless-stopped` em todos os servicos. Isso significa:

- Se a VM reiniciar, os containers sobem novamente quando o Docker iniciar.
- Se voce parar manualmente com `docker compose stop`, eles permanecem parados.
- Para subir novamente manualmente, use `docker compose up -d`.

### Parar ou remover

Parar sem apagar dados:

```bash
docker compose stop
```

Remover containers sem apagar volumes:

```bash
docker compose down
```

Remover containers e dados persistidos:

```bash
docker compose down -v
```

## Conectores no Docker Compose

O Compose inclui os conectores presentes em `connectors/`.

Conectores que sobem no `docker compose up -d` sem API key externa:

- `connector-export-file-stix`
- `connector-export-file-csv`
- `connector-export-file-txt`
- `connector-import-file-stix`
- `connector-import-document`
- `connector-analysis`
- `connector-malware-bazaar`
- `connector-mitre`
- `connector-malpedia`
- `connector-opencti-datasets`
- `connector-cisa`

Conectores que precisam de configuracao adicional:

- `connector-abuseipdb`: precisa de `ABUSEIPDB_API_KEY`
- `connector-alienvault`: precisa de `ALIENVAULT_API_KEY`
- `connector-cuckoo-sandbox`: precisa de `CUCKOO_API_URL` e `CUCKOO_BASE_URL`

Configure as variaveis no `.env`:

```bash
ABUSEIPDB_API_KEY=sua-chave-abuseipdb
ALIENVAULT_API_KEY=sua-chave-alienvault
CUCKOO_API_URL=https://seu-cuckoo/api/
CUCKOO_BASE_URL=https://seu-cuckoo/cuckoo/
```

Para subir AbuseIPDB e AlienVault:

```bash
docker compose --profile api-key up -d connector-abuseipdb connector-alienvault
```

Para subir Cuckoo Sandbox:

```bash
docker compose --profile cuckoo up -d connector-cuckoo-sandbox
```
