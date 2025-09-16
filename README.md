# Data Catalog OpenMetadata

Um projeto para implementação e configuração do OpenMetadata como catálogo de dados corporativo, utilizando Docker Compose para orquestração dos serviços.

## Sobre o Projeto

Este projeto fornece uma configuração completa do OpenMetadata v1.9.7, uma plataforma open-source de descoberta e governança de dados. O OpenMetadata permite catalogar, descobrir e colaborar em torno dos ativos de dados da sua organização.

## Arquitetura

O projeto utiliza uma arquitetura baseada em microserviços com os seguintes componentes:

- **OpenMetadata Server**: Servidor principal da aplicação
- **Base de Dados**: MySQL ou PostgreSQL para armazenamento de metadados
- **Elasticsearch**: Motor de busca para indexação e pesquisa
- **Airflow**: Orquestração de pipelines de ingestão de dados
- **Interface Web**: Dashboard para visualização e gestão

## Pré-requisitos

- Docker Engine 20.10+
- Docker Compose 2.0+
- Pelo menos 4GB de RAM disponível
- Portas disponíveis: 3306/5432, 8080, 8585, 8586, 9200, 9300

## Instalação e Configuração

### Opção 1: MySQL (Recomendado)

```bash
# Clone o repositório
git clone <repository-url>
cd data-catalog-openmetadata

# Inicie os serviços com MySQL
cd openmetadata-docker
docker-compose up -d
```

### Opção 2: PostgreSQL

```bash
# Inicie os serviços com PostgreSQL
cd openmetadata-docker
docker-compose -f docker-compose-postgres.yml up -d
```

## Acesso aos Serviços

Após a inicialização completa (pode levar alguns minutos):

- **OpenMetadata UI**: http://localhost:8585
- **Airflow**: http://localhost:8080
- **Elasticsearch**: http://localhost:9200

### Credenciais Padrão

- **OpenMetadata**: admin / admin


## Estrutura do Projeto

```
data-catalog-openmetadata/
├── main.py                     # Script principal Python
├── pyproject.toml             # Configuração do projeto Python
├── README.md                  # Documentação
└── openmetadata-docker/       # Configurações Docker
    ├── docker-compose.yml     # Compose com MySQL
    ├── docker-compose-postgres.yml  # Compose com PostgreSQL
    └── docker-volume/         # Volumes persistentes
        └── db-data-postgres/  # Dados PostgreSQL
```

## Configuração Avançada

### Variáveis de Ambiente

O projeto suporta customização através de variáveis de ambiente:

```bash
# Configurações do servidor
export OPENMETADATA_CLUSTER_NAME=meu-cluster
export SERVER_PORT=8585
export LOG_LEVEL=INFO

# Configurações de autenticação
export AUTHENTICATION_PROVIDER=basic
export AUTHENTICATION_ENABLE_SELF_SIGNUP=true

# Configurações de base de dados
export DB_USER=meu_usuario
export DB_USER_PASSWORD=minha_senha
export OM_DATABASE=minha_base_dados
```

### Autenticação OIDC

Para configurar autenticação com provedores OIDC (Google, Azure, etc.):

```bash
export AUTHENTICATION_PROVIDER=google
export OIDC_CLIENT_ID=seu-client-id
export OIDC_CLIENT_SECRET=seu-client-secret
export OIDC_DISCOVERY_URI=https://accounts.google.com/.well-known/openid_configuration
```

### Configuração SMTP

Para notificações por email:

```bash
export AUTHORIZER_ENABLE_SMTP=true
export SMTP_SERVER_ENDPOINT=smtp.gmail.com
export SMTP_SERVER_PORT=587
export SMTP_SERVER_USERNAME=seu-email@gmail.com
export SMTP_SERVER_PWD=sua-senha
```

## Gestão de Dados

### Backup

```bash
# Backup MySQL
docker exec openmetadata_mysql mysqldump -u root -ppassword openmetadata_db > backup.sql

# Backup PostgreSQL
docker exec openmetadata_postgresql pg_dump -U postgres openmetadata_db > backup.sql
```

### Restauração

```bash
# Restauração MySQL
docker exec -i openmetadata_mysql mysql -u root -ppassword openmetadata_db < backup.sql

# Restauração PostgreSQL
docker exec -i openmetadata_postgresql psql -U postgres -d openmetadata_db < backup.sql
```

## Monitorização

### Verificar Status dos Serviços

```bash
# Status geral
docker-compose ps

# Logs específicos
docker-compose logs openmetadata-server
docker-compose logs ingestion
docker-compose logs elasticsearch
```

### Health Checks

- OpenMetadata: http://localhost:8586/healthcheck
- Elasticsearch: http://localhost:9200/_cluster/health

## Resolução de Problemas

### Problemas Comuns

1. **Serviços não iniciam**: Verificar se as portas estão disponíveis
2. **Erro de memória**: Aumentar heap size com `OPENMETADATA_HEAP_OPTS`
3. **Elasticsearch falha**: Verificar se há pelo menos 2GB de RAM disponível
4. **Migração falha**: Aguardar que a base de dados esteja completamente inicializada

### Logs Úteis

```bash
# Logs de migração
docker-compose logs execute-migrate-all

# Logs do servidor principal
docker-compose logs -f openmetadata-server

# Logs do Airflow
docker-compose logs -f ingestion
```

## Desenvolvimento

### Executar o Script Python

```bash
# Instalar dependências
pip install -e .

# Executar
python main.py
```

### Personalização

O arquivo `main.py` pode ser estendido para:
- Automatizar configurações iniciais
- Integrar com sistemas externos
- Implementar workflows customizados

## Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## Licença

Este projeto está licenciado sob a Licença Apache 2.0 - veja o arquivo LICENSE para detalhes.

## Recursos Adicionais

- [Documentação Oficial OpenMetadata](https://docs.open-metadata.org/)
- [Guia de Conectores](https://docs.open-metadata.org/connectors)
- [API Reference](https://docs.open-metadata.org/swagger.html)
- [Comunidade Slack](https://slack.open-metadata.org/)

## Suporte

Para questões e suporte:
- Abra uma issue no repositório
- Consulte a documentação oficial
- Participe da comunidade Slack do OpenMetadata