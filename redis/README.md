# Redis

Stack Redis com RedisInsight para gerenciamento visual.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### Redis
- **Imagem**: `redis:7-alpine`
- **Porta**: `6379`
- **Container**: `redis`
- **Persistência**: AOF (Append Only File) habilitado

### RedisInsight
- **Imagem**: `redis/redisinsight:latest`
- **Porta**: `8001`
- **Container**: `redis-insight`
- **URL**: http://localhost:8001

## 🔌 String de Conexão

```
redis://localhost:6379
```

## 💾 Persistência

- **Redis**: Dados persistidos no volume `redis_data`
- **RedisInsight**: Configurações salvas no volume `redis_insight_data`

A persistência AOF está habilitada para garantir durabilidade dos dados.

## 🛠️ Comandos Úteis

### Ver logs
```bash
docker-compose logs -f redis
```

### Acessar CLI do Redis
```bash
docker exec -it redis redis-cli
```

### Comandos Redis CLI
```bash
# Ping
PING

# Listar todas as chaves
KEYS *

# Obter valor
GET <chave>

# Definir valor
SET <chave> <valor>

# Verificar se chave existe
EXISTS <chave>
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
const redis = require('redis');

const client = redis.createClient({
  url: 'redis://localhost:6379'
});

client.on('error', (err) => console.log('Redis Client Error', err));

async function main() {
  await client.connect();
  
  // SET e GET
  await client.set('chave', 'valor');
  const valor = await client.get('chave');
  console.log(valor); // 'valor'
  
  // Hash
  await client.hSet('usuario:1', {
    nome: 'João',
    email: 'joao@example.com'
  });
  const usuario = await client.hGetAll('usuario:1');
  console.log(usuario);
  
  // List
  await client.lPush('lista', 'item1', 'item2');
  const itens = await client.lRange('lista', 0, -1);
  console.log(itens);
  
  await client.quit();
}

main();
```

### Next.js (API Route)

```javascript
// pages/api/cache.js ou app/api/cache/route.js
import { createClient } from 'redis';

const client = createClient({
  url: process.env.REDIS_URL || 'redis://localhost:6379'
});

client.on('error', (err) => console.log('Redis Client Error', err));

export default async function handler(req, res) {
  if (!client.isOpen) {
    await client.connect();
  }
  
  if (req.method === 'GET') {
    const { key } = req.query;
    const value = await client.get(key);
    res.status(200).json({ key, value });
  } else if (req.method === 'POST') {
    const { key, value } = req.body;
    await client.set(key, value);
    res.status(200).json({ success: true });
  }
}
```

### C# (.NET)

```csharp
using StackExchange.Redis;

var connection = await ConnectionMultiplexer.ConnectAsync("localhost:6379");
var db = connection.GetDatabase();

// SET e GET
await db.StringSetAsync("chave", "valor");
var valor = await db.StringGetAsync("chave");
Console.WriteLine(valor); // "valor"

// Hash
var hash = new HashEntry[]
{
    new HashEntry("nome", "João"),
    new HashEntry("email", "joao@example.com")
};
await db.HashSetAsync("usuario:1", hash);
var usuario = await db.HashGetAllAsync("usuario:1");

// List
await db.ListLeftPushAsync("lista", new RedisValue[] { "item1", "item2" });
var itens = await db.ListRangeAsync("lista");
```

### Python

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# SET e GET
r.set('chave', 'valor')
valor = r.get('chave')
print(valor)  # 'valor'

# Hash
r.hset('usuario:1', mapping={
    'nome': 'João',
    'email': 'joao@example.com'
})
usuario = r.hgetall('usuario:1')
print(usuario)

# List
r.lpush('lista', 'item1', 'item2')
itens = r.lrange('lista', 0, -1)
print(itens)
```

## 🔍 Healthcheck

O Redis possui healthcheck configurado que verifica a saúde do serviço a cada 10 segundos.

## 📊 RedisInsight

A interface RedisInsight permite:
- Visualizar todas as chaves e valores
- Executar comandos Redis
- Monitorar performance
- Analisar memória
- Ver logs lentos
