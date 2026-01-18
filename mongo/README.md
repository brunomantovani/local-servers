# MongoDB

Stack MongoDB com Mongo Express para gerenciamento visual.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### MongoDB
- **Imagem**: `mongo:latest`
- **Porta**: `27017`
- **Container**: `mongo`

### Mongo Express
- **Imagem**: `mongo-express:latest`
- **Porta**: `8081`
- **Container**: `mongo-express`
- **URL**: http://localhost:8081

## 🔐 Credenciais

### MongoDB
- **Usuário root**: `sa`
- **Senha root**: `Password`

### Mongo Express (UI)
- **Usuário**: `admin`
- **Senha**: `admin`

## 🔌 String de Conexão

```
mongodb://sa:Password@localhost:27017/
```

## 💾 Persistência

Os dados são persistidos no volume `mongo_data` e mantidos entre reinicializações.

## 🛠️ Comandos Úteis

### Ver logs
```bash
docker-compose logs -f mongo
```

### Acessar shell do MongoDB
```bash
docker exec -it mongo mongosh -u sa -p Password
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
const { MongoClient } = require('mongodb');
const uri = 'mongodb://sa:Password@localhost:27017/';
const client = new MongoClient(uri);
```

### Conectar via Python
```python
from pymongo import MongoClient
client = MongoClient('mongodb://sa:Password@localhost:27017/')
```

## 🔍 Healthcheck

O MongoDB possui healthcheck configurado que verifica a saúde do serviço a cada 10 segundos.
