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

### Node.js - Elasticsearch

```javascript
const { Client } = require('@elastic/elasticsearch');

const client = new Client({ node: 'http://localhost:9200' });

async function main() {
  // Criar índice
  await client.indices.create({
    index: 'meu-indice',
    body: {
      mappings: {
        properties: {
          campo: { type: 'text' },
          timestamp: { type: 'date' }
        }
      }
    }
  });
  
  // Indexar documento
  await client.index({
    index: 'meu-indice',
    body: {
      campo: 'valor',
      timestamp: new Date()
    }
  });
  
  // Buscar documentos
  const { body } = await client.search({
    index: 'meu-indice',
    body: {
      query: {
        match: { campo: 'valor' }
      }
    }
  });
  
  console.log(body.hits.hits);
}

main().catch(console.error);
```

### Next.js - Elasticsearch (API Route)

```javascript
// pages/api/search.js ou app/api/search/route.js
import { Client } from '@elastic/elasticsearch';

const client = new Client({
  node: process.env.ELASTICSEARCH_URL || 'http://localhost:9200'
});

export default async function handler(req, res) {
  if (req.method === 'POST') {
    try {
      const { body } = await client.search({
        index: 'meu-indice',
        body: {
          query: {
            match: req.body.query
          }
        }
      });
      res.status(200).json(body.hits.hits);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

### C# (.NET) - Elasticsearch

```csharp
using Nest;

var settings = new ConnectionSettings(new Uri("http://localhost:9200"))
    .DefaultIndex("meu-indice");

var client = new ElasticClient(settings);

// Criar índice
await client.Indices.CreateAsync("meu-indice", c => c
    .Map(m => m
        .Properties(p => p
            .Text(t => t.Name("campo"))
            .Date(d => d.Name("timestamp"))
        )
    )
);

// Indexar documento
var documento = new
{
    campo = "valor",
    timestamp = DateTime.Now
};

await client.IndexDocumentAsync(documento);

// Buscar documentos
var searchResponse = await client.SearchAsync<dynamic>(s => s
    .Query(q => q
        .Match(m => m
            .Field("campo")
            .Query("valor")
        )
    )
);

foreach (var hit in searchResponse.Hits)
{
    Console.WriteLine(hit.Source);
}
```

### Python - Elasticsearch

```python
from elasticsearch import Elasticsearch
from datetime import datetime

es = Elasticsearch(['http://localhost:9200'])

# Criar índice
es.indices.create(
    index='meu-indice',
    body={
        'mappings': {
            'properties': {
                'campo': {'type': 'text'},
                'timestamp': {'type': 'date'}
            }
        }
    }
)

# Indexar documento
doc = {
    'campo': 'valor',
    'timestamp': datetime.now()
}
es.index(index='meu-indice', body=doc)

# Buscar documentos
result = es.search(
    index='meu-indice',
    body={
        'query': {
            'match': {'campo': 'valor'}
        }
    }
)

for hit in result['hits']['hits']:
    print(hit['_source'])
```

### Node.js - Logstash (UDP)

```javascript
const dgram = require('dgram');
const client = dgram.createSocket('udp4');

function sendLog(level, message, metadata = {}) {
  const logEntry = JSON.stringify({
    level,
    message,
    timestamp: new Date().toISOString(),
    ...metadata
  });
  
  client.send(logEntry, 5003, 'localhost', (err) => {
    if (err) console.error('Erro ao enviar log:', err);
  });
}

sendLog('info', 'Aplicação iniciada', { service: 'my-app' });
sendLog('error', 'Erro ao processar requisição', { statusCode: 500 });
```

### Node.js - Logstash (TCP)

```javascript
const net = require('net');

function sendLogToLogstash(level, message, metadata = {}) {
  const client = new net.Socket();
  
  const logEntry = JSON.stringify({
    level,
    message,
    timestamp: new Date().toISOString(),
    ...metadata
  });
  
  client.connect(5004, 'localhost', () => {
    client.write(logEntry + '\n');
    client.end();
  });
  
  client.on('error', (err) => {
    console.error('Erro ao enviar log:', err);
  });
}

sendLogToLogstash('info', 'Aplicação iniciada', { service: 'my-app' });
```

### C# (.NET) - Logstash

```csharp
using System.Net.Sockets;
using System.Text;
using System.Text.Json;

async Task SendLogToLogstash(string level, string message, object metadata = null)
{
    using var client = new TcpClient();
    await client.ConnectAsync("localhost", 5004);
    
    var logEntry = new
    {
        level,
        message,
        timestamp = DateTime.UtcNow,
        metadata
    };
    
    var json = JsonSerializer.Serialize(logEntry);
    var data = Encoding.UTF8.GetBytes(json + "\n");
    
    await client.GetStream().WriteAsync(data);
}

await SendLogToLogstash("info", "Aplicação iniciada", new { service = "my-app" });
```

### Python - Logstash

```python
import socket
import json
from datetime import datetime

def send_log_to_logstash(level, message, metadata=None):
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        sock.connect(('localhost', 5004))
        log_entry = {
            'level': level,
            'message': message,
            'timestamp': datetime.utcnow().isoformat(),
            **(metadata or {})
        }
        sock.sendall((json.dumps(log_entry) + '\n').encode())
    finally:
        sock.close()

send_log_to_logstash('info', 'Aplicação iniciada', {'service': 'my-app'})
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
