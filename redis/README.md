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

### Conectar via Node.js
```javascript
const redis = require('redis');
const client = redis.createClient({
  url: 'redis://localhost:6379'
});
```

### Conectar via Python
```python
import redis
r = redis.Redis(host='localhost', port=6379, decode_responses=True)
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
