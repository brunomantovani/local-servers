# Kafka

Apache Kafka em modo KRaft (sem Zookeeper) com Kafka UI para gerenciamento visual.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### Kafka
- **Imagem**: `apache/kafka:latest`
- **Porta Broker**: `9092`
- **Porta Controller**: `9093`
- **Container**: `kafka`
- **Modo**: KRaft (sem Zookeeper)

### Kafka UI
- **Imagem**: `provectuslabs/kafka-ui:latest`
- **Porta**: `8080`
- **Container**: `kafka-ui`
- **URL**: http://localhost:8080

## 🔌 Bootstrap Servers

```
localhost:9092
```

## 💾 Persistência

Os dados são persistidos no volume `kafka_data` e mantidos entre reinicializações.

## 🛠️ Comandos Úteis

### Ver logs
```bash
docker-compose logs -f kafka
```

### Acessar shell do Kafka
```bash
docker exec -it kafka bash
```

### Criar tópico (dentro do container)
```bash
kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --replication-factor 1 \
  --partitions 3 \
  --topic meu-topico
```

### Listar tópicos
```bash
kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Produzir mensagem
```bash
kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic meu-topico
```

### Consumir mensagens
```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic meu-topico \
  --from-beginning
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
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

const producer = kafka.producer();
const consumer = kafka.consumer({ groupId: 'my-group' });

async function main() {
  // Producer
  await producer.connect();
  await producer.send({
    topic: 'meu-topico',
    messages: [
      { value: JSON.stringify({ key: 'valor', timestamp: Date.now() }) }
    ]
  });
  console.log('Mensagem enviada');
  
  // Consumer
  await consumer.connect();
  await consumer.subscribe({ topic: 'meu-topico', fromBeginning: true });
  
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      console.log({
        topic,
        partition,
        offset: message.offset,
        value: message.value.toString()
      });
    }
  });
}

main().catch(console.error);
```

### Next.js (API Route)

```javascript
// pages/api/kafka.js ou app/api/kafka/route.js
import { Kafka } from 'kafkajs';

const kafka = new Kafka({
  clientId: 'nextjs-app',
  brokers: [process.env.KAFKA_BROKER || 'localhost:9092']
});

const producer = kafka.producer();

export default async function handler(req, res) {
  if (req.method === 'POST') {
    try {
      await producer.connect();
      await producer.send({
        topic: 'meu-topico',
        messages: [
          { value: JSON.stringify(req.body) }
        ]
      });
      await producer.disconnect();
      res.status(200).json({ success: true });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

### C# (.NET)

```csharp
using Confluent.Kafka;

// Producer
var config = new ProducerConfig { BootstrapServers = "localhost:9092" };
using var producer = new ProducerBuilder<Null, string>(config).Build();

var message = new Message<Null, string>
{
    Value = JsonSerializer.Serialize(new { key = "valor", timestamp = DateTime.Now })
};

var result = await producer.ProduceAsync("meu-topico", message);
Console.WriteLine($"Mensagem enviada: {result.Offset}");

// Consumer
var consumerConfig = new ConsumerConfig
{
    BootstrapServers = "localhost:9092",
    GroupId = "my-group",
    AutoOffsetReset = AutoOffsetReset.Earliest
};

using var consumer = new ConsumerBuilder<Ignore, string>(consumerConfig).Build();
consumer.Subscribe("meu-topico");

try
{
    while (true)
    {
        var result = consumer.Consume(TimeSpan.FromSeconds(1));
        if (result != null)
        {
            Console.WriteLine($"Mensagem recebida: {result.Message.Value}");
        }
    }
}
catch (ConsumeException e)
{
    Console.WriteLine($"Erro: {e.Error.Reason}");
}
```

### Python

```python
from kafka import KafkaProducer, KafkaConsumer
import json

# Producer
producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

message = {'key': 'valor', 'timestamp': 1234567890}
producer.send('meu-topico', message)
producer.flush()
print('Mensagem enviada')

# Consumer
consumer = KafkaConsumer(
    'meu-topico',
    bootstrap_servers=['localhost:9092'],
    group_id='my-group',
    value_deserializer=lambda m: json.loads(m.decode('utf-8')),
    auto_offset_reset='earliest'
)

for message in consumer:
    print(f"Mensagem recebida: {message.value}")
```

## 🔍 Healthcheck

O Kafka possui healthcheck configurado que verifica a saúde do serviço a cada 30 segundos.

## 📊 Kafka UI

A interface web permite:
- Visualizar e criar tópicos
- Ver partições e offsets
- Monitorar consumer groups
- Visualizar mensagens
- Produzir mensagens de teste
- Ver métricas e estatísticas
- Gerenciar configurações

## ⚙️ Configuração KRaft

Este setup usa o modo KRaft (Kafka Raft), que elimina a necessidade do Zookeeper:
- **KAFKA_PROCESS_ROLES**: `broker,controller` - Kafka atua como broker e controller
- **KAFKA_CONTROLLER_QUORUM_VOTERS**: `1@localhost:9093` - Configuração do quorum
- **KAFKA_NUM_PARTITIONS**: `3` - Número padrão de partições para novos tópicos
