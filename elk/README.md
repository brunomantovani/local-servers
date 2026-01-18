# ELK Stack

Elasticsearch, Logstash e Kibana para análise e visualização de logs.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### Elasticsearch
- **Imagem**: `docker.elastic.co/elasticsearch/elasticsearch:latest`
- **Porta HTTP**: `9200`
- **Porta Transport**: `9300`
- **Container**: `elasticsearch`
- **URL**: http://localhost:9200

### Kibana
- **Imagem**: `docker.elastic.co/kibana/kibana:latest`
- **Porta**: `5601`
- **Container**: `kibana`
- **URL**: http://localhost:5601

### Logstash
- **Imagem**: `docker.elastic.co/logstash/logstash:latest`
- **Porta UDP**: `5003`
- **Porta TCP**: `5004`
- **Container**: `logstash`
- **Configuração**: `./logstash.conf`

## 💾 Persistência

Os dados do Elasticsearch são persistidos no volume `es_data` e mantidos entre reinicializações.

## 🛠️ Comandos Úteis

### Ver logs
```bash
# Elasticsearch
docker-compose logs -f elasticsearch

# Kibana
docker-compose logs -f kibana

# Logstash
docker-compose logs -f logstash
```

### Verificar saúde do Elasticsearch
```bash
curl http://localhost:9200/_cluster/health
```

### Listar índices
```bash
curl http://localhost:9200/_cat/indices?v
```

### Criar índice
```bash
curl -X PUT "localhost:9200/meu-indice"
```

### Enviar documento
```bash
curl -X POST "localhost:9200/meu-indice/_doc" \
  -H 'Content-Type: application/json' \
  -d '{"campo": "valor"}'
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
const { Client } = require('@elastic/elasticsearch');
const client = new Client({ node: 'http://localhost:9200' });
```

### Conectar via Python
```python
from elasticsearch import Elasticsearch
es = Elasticsearch(['http://localhost:9200'])
```

### Enviar logs para Logstash (UDP)
```javascript
const dgram = require('dgram');
const client = dgram.createSocket('udp4');
const message = JSON.stringify({ level: 'info', message: 'Hello Logstash' });
client.send(message, 5003, 'localhost');
```

### Enviar logs para Logstash (TCP)
```javascript
const net = require('net');
const client = new net.Socket();
client.connect(5004, 'localhost', () => {
  client.write(JSON.stringify({ level: 'info', message: 'Hello Logstash' }));
});
```

## 🔍 Healthcheck

- **Elasticsearch**: Verifica saúde do cluster a cada 30 segundos
- **Kibana**: Verifica status da API a cada 30 segundos

## 📊 Kibana

A interface Kibana permite:
- Visualizar e pesquisar dados do Elasticsearch
- Criar dashboards e visualizações
- Analisar logs em tempo real
- Criar queries e filtros
- Gerenciar índices e mappings

### Primeiros Passos no Kibana

1. Acesse http://localhost:5601
2. Vá em **Stack Management** > **Index Patterns**
3. Crie um index pattern (ex: `logstash-*`)
4. Explore os dados em **Discover**

## ⚙️ Configuração Logstash

O Logstash está configurado através do arquivo `logstash.conf` que:
- Recebe logs via UDP (porta 5003) e TCP (porta 5004)
- Processa e envia para o Elasticsearch

### Personalizar Logstash

Edite o arquivo `logstash.conf` para ajustar:
- Inputs (fontes de dados)
- Filters (processamento)
- Outputs (destinos)

## 🔒 Segurança

⚠️ **Atenção**: Esta configuração está com segurança desabilitada (`xpack.security.enabled=false`) para facilitar desenvolvimento local. Para produção, habilite a segurança do X-Pack.

## 📈 Recursos de Memória

- **Elasticsearch**: 512MB heap (ajustável via `ES_JAVA_OPTS`)
- **Logstash**: 256MB heap (ajustável via `LS_JAVA_OPTS`)

Para aumentar a memória, edite as variáveis de ambiente no `docker-compose.yml`.
