# MSSQL Server

Microsoft SQL Server 2022 com Adminer para gerenciamento visual.

## 🚀 Iniciar

```bash
docker-compose up -d
```

## 📊 Componentes

### MSSQL Server
- **Imagem**: `mcr.microsoft.com/mssql/server:2022-latest`
- **Porta**: `1433`
- **Container**: `mssqlserver`
- **Edição**: Developer (gratuita para desenvolvimento)

### Adminer
- **Imagem**: `adminer:latest`
- **Porta**: `8082`
- **Container**: `adminer`
- **URL**: http://localhost:8082

## 🔐 Credenciais

- **Usuário**: `sa`
- **Senha**: `Password!`
- **Database**: `master` (padrão)

## 🔌 String de Conexão

### SQL Server Connection String
```
Server=localhost,1433;Database=master;User Id=sa;Password=Password!;TrustServerCertificate=True;
```

### JDBC
```
jdbc:sqlserver://localhost:1433;databaseName=master;user=sa;password=Password!;trustServerCertificate=true;
```

## 💾 Persistência

Os dados são persistidos no volume `mssql_data` e mantidos entre reinicializações.

## 🛠️ Comandos Úteis

### Ver logs
```bash
docker-compose logs -f mssqlserver
```

### Acessar SQLCMD
```bash
docker exec -it mssqlserver /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P 'Password!' -Q "SELECT @@VERSION"
```

### Executar query
```bash
docker exec -it mssqlserver /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P 'Password!' \
  -Q "SELECT name FROM sys.databases"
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
const sql = require('mssql');
const config = {
  server: 'localhost',
  port: 1433,
  user: 'sa',
  password: 'Password!',
  database: 'master',
  options: {
    trustServerCertificate: true
  }
};
```

### Conectar via Python
```python
import pyodbc
conn = pyodbc.connect(
    'DRIVER={ODBC Driver 17 for SQL Server};'
    'SERVER=localhost,1433;'
    'DATABASE=master;'
    'UID=sa;'
    'PWD=Password!'
)
```

### Conectar via .NET
```csharp
var connectionString = "Server=localhost,1433;Database=master;User Id=sa;Password=Password!;TrustServerCertificate=True;";
using var connection = new SqlConnection(connectionString);
```

## 🔍 Healthcheck

O MSSQL Server possui healthcheck configurado que verifica a saúde do serviço a cada 30 segundos.

## 📊 Adminer

A interface Adminer permite:
- Conectar ao banco de dados
- Executar queries SQL
- Gerenciar tabelas, views e procedures
- Importar/exportar dados
- Visualizar estrutura do banco

### Como usar o Adminer

1. Acesse http://localhost:8082
2. Selecione **SQL Server** como sistema
3. Preencha:
   - **Servidor**: `mssqlserver`
   - **Usuário**: `sa`
   - **Senha**: `Password!`
   - **Base de dados**: `master` (ou deixe em branco)
4. Clique em **Entrar**

## ⚠️ Notas Importantes

- A senha deve atender aos requisitos de complexidade do SQL Server
- A edição Developer é gratuita apenas para desenvolvimento/teste
- Para produção, considere usar edições licenciadas apropriadas
