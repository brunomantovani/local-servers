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
- **Senha root**: `password`

### Mongo Express (UI)
- **Usuário**: `admin`
- **Senha**: `admin`

## 🔌 String de Conexão

```
mongodb://sa:password@localhost:27017/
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
docker exec -it mongo mongosh -u sa -p password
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
const { MongoClient } = require('mongodb');

const uri = 'mongodb://sa:password@localhost:27017/';
const client = new MongoClient(uri);

async function main() {
  try {
    await client.connect();
    console.log('Conectado ao MongoDB');
    
    const db = client.db('meu-banco');
    const collection = db.collection('usuarios');
    
    // Inserir documento
    await collection.insertOne({ nome: 'João', email: 'joao@example.com' });
    
    // Buscar documentos
    const usuarios = await collection.find({}).toArray();
    console.log(usuarios);
  } finally {
    await client.close();
  }
}

main().catch(console.error);
```

### Next.js (API Route)

```javascript
// pages/api/users.js ou app/api/users/route.js
import { MongoClient } from 'mongodb';

const uri = process.env.MONGODB_URI || 'mongodb://sa:password@localhost:27017/';
const client = new MongoClient(uri);

export default async function handler(req, res) {
  if (req.method === 'GET') {
    try {
      await client.connect();
      const db = client.db('meu-banco');
      const users = await db.collection('usuarios').find({}).toArray();
      res.status(200).json(users);
    } catch (error) {
      res.status(500).json({ error: error.message });
    } finally {
      await client.close();
    }
  }
}
```

### C# (.NET)

```csharp
using MongoDB.Driver;

var connectionString = "mongodb://sa:password@localhost:27017/";
var client = new MongoClient(connectionString);
var database = client.GetDatabase("meu-banco");
var collection = database.GetCollection<BsonDocument>("usuarios");

// Inserir documento
var document = new BsonDocument
{
    { "nome", "João" },
    { "email", "joao@example.com" }
};
await collection.InsertOneAsync(document);

// Buscar documentos
var usuarios = await collection.Find(new BsonDocument()).ToListAsync();
foreach (var usuario in usuarios)
{
    Console.WriteLine(usuario);
}
```

### Python

```python
from pymongo import MongoClient
from pymongo.errors import ConnectionFailure

try:
    client = MongoClient('mongodb://sa:password@localhost:27017/')
    db = client['meu-banco']
    collection = db['usuarios']
    
    # Inserir documento
    result = collection.insert_one({
        'nome': 'João',
        'email': 'joao@example.com'
    })
    print(f'Documento inserido com ID: {result.inserted_id}')
    
    # Buscar documentos
    usuarios = collection.find({})
    for usuario in usuarios:
        print(usuario)
        
except ConnectionFailure as e:
    print(f'Erro de conexão: {e}')
```

## 🔍 Healthcheck

O MongoDB possui healthcheck configurado que verifica a saúde do serviço a cada 10 segundos.
