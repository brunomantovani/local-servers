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

### Conectar via Node.js
```javascript
const { Kafka } = require('kafkajs');
const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});
```

### Conectar via Python
```python
from kafka import KafkaProducer, KafkaConsumer

producer = KafkaProducer(bootstrap_servers=['localhost:9092'])
consumer = KafkaConsumer('meu-topico', bootstrap_servers=['localhost:9092'])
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
