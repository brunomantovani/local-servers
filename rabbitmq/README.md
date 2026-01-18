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

- **Usuário padrão**: `sa`
- **Senha padrão**: `password`
- **Virtual Host padrão**: `/`

## 🔌 String de Conexão

```
amqp://sa:password@localhost:5672/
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

### Node.js

```javascript
const amqp = require('amqplib');

async function main() {
  const connection = await amqp.connect('amqp://sa:password@localhost:5672');
  const channel = await connection.createChannel();
  
  const queue = 'minha-fila';
  await channel.assertQueue(queue, { durable: false });
  
  // Producer
  channel.sendToQueue(queue, Buffer.from('Mensagem de teste'));
  console.log("Mensagem enviada");
  
  // Consumer
  channel.consume(queue, (msg) => {
    if (msg) {
      console.log("Mensagem recebida:", msg.content.toString());
      channel.ack(msg);
    }
  });
  
  // Fechar após 5 segundos
  setTimeout(() => {
    connection.close();
    process.exit(0);
  }, 5000);
}

main().catch(console.error);
```

### Next.js (API Route)

```javascript
// pages/api/queue.js ou app/api/queue/route.js
import amqp from 'amqplib';

const connectionString = process.env.RABBITMQ_URL || 'amqp://sa:password@localhost:5672';

export default async function handler(req, res) {
  if (req.method === 'POST') {
    try {
      const connection = await amqp.connect(connectionString);
      const channel = await connection.createChannel();
      const queue = 'minha-fila';
      
      await channel.assertQueue(queue, { durable: false });
      channel.sendToQueue(queue, Buffer.from(JSON.stringify(req.body)));
      
      await channel.close();
      await connection.close();
      
      res.status(200).json({ success: true });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

### C# (.NET)

```csharp
using RabbitMQ.Client;
using System.Text;

var factory = new ConnectionFactory()
{
    HostName = "localhost",
    UserName = "sa",
    Password = "password"
};

using var connection = factory.CreateConnection();
using var channel = connection.CreateModel();

string queueName = "minha-fila";
channel.QueueDeclare(queue: queueName, durable: false, exclusive: false, autoDelete: false, arguments: null);

// Producer
string message = "Mensagem de teste";
var body = Encoding.UTF8.GetBytes(message);
channel.BasicPublish(exchange: "", routingKey: queueName, basicProperties: null, body: body);
Console.WriteLine($"Mensagem enviada: {message}");

// Consumer
var consumer = new EventingBasicConsumer(channel);
consumer.Received += (model, ea) =>
{
    var body = ea.Body.ToArray();
    var message = Encoding.UTF8.GetString(body);
    Console.WriteLine($"Mensagem recebida: {message}");
};
channel.BasicConsume(queue: queueName, autoAck: true, consumer: consumer);
```

### Python

```python
import pika
import json

connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost', 5672, '/', 
    pika.PlainCredentials('sa', 'password'))
)
channel = connection.channel()

queue = 'minha-fila'
channel.queue_declare(queue=queue, durable=False)

# Producer
message = {'tipo': 'teste', 'conteudo': 'Mensagem de teste'}
channel.basic_publish(
    exchange='',
    routing_key=queue,
    body=json.dumps(message)
)
print("Mensagem enviada")

# Consumer
def callback(ch, method, properties, body):
    print(f"Mensagem recebida: {body.decode()}")
    ch.basic_ack(delivery_tag=method.delivery_tag)

channel.basic_consume(queue=queue, on_message_callback=callback)
print('Aguardando mensagens...')
channel.start_consuming()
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
