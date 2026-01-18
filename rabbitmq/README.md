# RabbitMQ

Message broker RabbitMQ com interface de gerenciamento web.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### RabbitMQ
- **Imagem**: `rabbitmq:3-management-alpine`
- **Porta AMQP**: `5672`
- **Porta Management UI**: `15672`
- **Container**: `rabbitmq`

## 🌐 Interface Web

- **URL**: http://localhost:15672
- **Usuário**: `admin`
- **Senha**: `admin`

## 🔐 Credenciais

- **Usuário padrão**: `admin`
- **Senha padrão**: `admin`
- **Virtual Host padrão**: `/`

## 🔌 String de Conexão

```
amqp://admin:admin@localhost:5672/
```

## 💾 Persistência

- **Dados**: Volume `rabbitmq_data` - mantém filas, exchanges e bindings
- **Logs**: Volume `rabbitmq_log` - mantém logs do RabbitMQ

## 🛠️ Comandos Úteis

### Ver logs
```bash
docker-compose logs -f rabbitmq
```

### Acessar CLI do RabbitMQ
```bash
docker exec -it rabbitmq rabbitmqctl
```

### Comandos RabbitMQ CLI
```bash
# Listar filas
rabbitmqctl list_queues

# Listar exchanges
rabbitmqctl list_exchanges

# Listar usuários
rabbitmqctl list_users

# Status do servidor
rabbitmqctl status
```

### Parar serviços
```bash
docker-compose down
```

### Parar e remover volumes (⚠️ apaga dados)
```bash
docker-compose down -v
```

## 📝 Exemplos de Uso

### Conectar via Node.js
```javascript
const amqp = require('amqplib');
const connection = await amqp.connect('amqp://admin:admin@localhost:5672');
```

### Conectar via Python
```python
import pika
connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost', 5672, '/', 
    pika.PlainCredentials('admin', 'admin'))
)
```

## 🔍 Healthcheck

O RabbitMQ possui healthcheck configurado que verifica a saúde do serviço a cada 30 segundos.

## 📊 Management UI

A interface web permite:
- Visualizar e gerenciar filas
- Monitorar exchanges e bindings
- Ver conexões e canais
- Gerenciar usuários e permissões
- Visualizar mensagens
- Monitorar performance e métricas
