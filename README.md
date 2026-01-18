# Local Servers

Repositório com configurações Docker Compose para serviços de desenvolvimento local, permitindo subir ferramentas sem necessidade de instalação na máquina.

## 📋 Serviços Disponíveis

| Serviço | Porta Principal | UI | Porta UI | Descrição |
|---------|----------------|-----|--------|-----------|
| **MongoDB** | 27017 | Mongo Express | 8081 | Banco de dados NoSQL |
| **Redis** | 6379 | RedisInsight | 8001 | Cache e armazenamento em memória |
| **RabbitMQ** | 5672 | Management UI | 15672 | Message broker |
| **Kafka** | 9092 | Kafka UI | 8080 | Plataforma de streaming de eventos |
| **MSSQL Server** | 1433 | Adminer | 8082 | Banco de dados relacional |
| **ELK Stack** | 9200 | Kibana | 5601 | Elasticsearch, Logstash e Kibana |

## 🚀 Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## 📦 Como Usar

### Subir um serviço específico

Navegue até o diretório do serviço desejado e execute:

```bash
cd <serviço>
docker-compose up -d
```

Exemplo:
```bash
cd mongo
docker-compose up -d
```

### Verificar containers ativos

```bash
docker container ls
```

### Parar um serviço

```bash
cd <serviço>
docker-compose down
```

### Parar e remover volumes (⚠️ apaga dados)

```bash
cd <serviço>
docker-compose down -v
```

## 🔗 Acessos e Credenciais

### Credenciais Padrão

**Serviços (Banco de Dados/Serviços):**
- **Usuário**: `sa`
- **Senha**: `password`

**Interfaces Web (UIs/Portais):**
- **Usuário**: `admin`
- **Senha**: `admin`

**Exceções:**
- **MSSQL Server**: Usuário `sa` (padrão do SQL Server) com senha `Password123!` (requisitos de complexidade)
- **Redis**: Sem autenticação (desenvolvimento)
- **Kafka**: Sem autenticação (desenvolvimento)
- **ELK Stack**: Sem autenticação (desenvolvimento)

### MongoDB
- **Conexão**: `mongodb://sa:password@localhost:27017/`
- **UI**: http://localhost:8081
- **Usuário UI**: `admin` / **Senha UI**: `admin`
- **Usuário DB**: `sa` / **Senha DB**: `password`

### Redis
- **Conexão**: `redis://localhost:6379`
- **UI**: http://localhost:8001
- **Senha**: Não configurada (desenvolvimento)

### RabbitMQ
- **Conexão AMQP**: `amqp://sa:password@localhost:5672/`
- **UI**: http://localhost:15672
- **Usuário**: `sa` / **Senha**: `password`

### Kafka
- **Bootstrap Servers**: `localhost:9092`
- **UI**: http://localhost:8080
- **Modo**: KRaft (sem Zookeeper)
- **Autenticação**: Não configurada (desenvolvimento)

### MSSQL Server
- **Conexão**: `Server=localhost,1433;Database=master;User Id=sa;Password=Password123!;`
- **UI**: http://localhost:8082
- **Usuário**: `sa` / **Senha**: `Password123!`
- **Nota**: Adminer usa as mesmas credenciais do SQL Server

### ELK Stack
- **Elasticsearch**: http://localhost:9200
- **Kibana**: http://localhost:5601
- **Logstash UDP**: `localhost:5003`
- **Logstash TCP**: `localhost:5004`
- **Autenticação**: Desabilitada (desenvolvimento)

## 📁 Estrutura do Projeto

```
local-servers/
├── elk/              # Elasticsearch, Logstash, Kibana
├── kafka/            # Apache Kafka + Kafka UI
├── mongo/            # MongoDB + Mongo Express
├── mssqlserver/      # MSSQL Server + Adminer
├── rabbitmq/         # RabbitMQ + Management UI
├── redis/            # Redis + RedisInsight
└── README.md         # Este arquivo
```

Cada diretório contém:
- `docker-compose.yml` - Configuração do serviço
- `README.md` - Documentação específica do serviço

## 🔧 Características

- ✅ **Persistência de dados** - Volumes Docker para manter dados entre reinicializações
- ✅ **Healthchecks** - Verificação automática de saúde dos serviços
- ✅ **UIs incluídas** - Interface visual para cada serviço quando disponível
- ✅ **Configurações atualizadas** - Versões recentes e melhores práticas
- ✅ **Modo desenvolvimento** - Configurado para uso local sem segurança avançada

## ⚠️ Avisos

- **Credenciais padrão**: As senhas são simples e destinadas apenas para desenvolvimento local
- **Produção**: Não use essas configurações em produção sem ajustes de segurança
- **Portas**: Certifique-se de que as portas não estejam em uso por outros serviços

## 📚 Documentação Individual

Cada serviço possui sua própria documentação detalhada:
- [ELK Stack](./elk/README.md)
- [Kafka](./kafka/README.md)
- [MongoDB](./mongo/README.md)
- [MSSQL Server](./mssqlserver/README.md)
- [RabbitMQ](./rabbitmq/README.md)
- [Redis](./redis/README.md)
