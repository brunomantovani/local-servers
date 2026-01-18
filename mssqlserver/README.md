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

- **Usuário**: `sa` (usuário padrão do SQL Server)
- **Senha**: `Password123!` (requisitos de complexidade do SQL Server)
- **Database**: `master` (padrão)

## 🔌 String de Conexão

### SQL Server Connection String
```
Server=localhost,1433;Database=master;User Id=sa;Password=Password123!;TrustServerCertificate=True;
```

### JDBC
```
jdbc:sqlserver://localhost:1433;databaseName=master;user=sa;password=Password123!;trustServerCertificate=true;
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
  -S localhost -U sa -P 'Password123!' -Q "SELECT @@VERSION"
```

### Executar query
```bash
docker exec -it mssqlserver /opt/mssql-tools/bin/sqlcmd \
  -S localhost -U sa -P 'Password123!' \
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

### Node.js

```javascript
const sql = require('mssql');

const config = {
  server: 'localhost',
  port: 1433,
  user: 'sa',
  password: 'Password123!',
  database: 'master',
  options: {
    trustServerCertificate: true,
    encrypt: false
  }
};

async function main() {
  try {
    const pool = await sql.connect(config);
    
    // Criar tabela
    await pool.request().query(`
      IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'Usuarios')
      CREATE TABLE Usuarios (
        Id INT PRIMARY KEY IDENTITY(1,1),
        Nome NVARCHAR(100),
        Email NVARCHAR(100)
      )
    `);
    
    // Inserir dados
    await pool.request()
      .input('nome', sql.NVarChar, 'João')
      .input('email', sql.NVarChar, 'joao@example.com')
      .query('INSERT INTO Usuarios (Nome, Email) VALUES (@nome, @email)');
    
    // Buscar dados
    const result = await pool.request().query('SELECT * FROM Usuarios');
    console.log(result.recordset);
    
    await pool.close();
  } catch (err) {
    console.error(err);
  }
}

main();
```

### Next.js (API Route)

```javascript
// pages/api/users.js ou app/api/users/route.js
import sql from 'mssql';

const config = {
  server: process.env.DB_SERVER || 'localhost',
  port: parseInt(process.env.DB_PORT || '1433'),
  user: process.env.DB_USER || 'sa',
  password: process.env.DB_PASSWORD || 'Password123!',
  database: process.env.DB_NAME || 'master',
  options: {
    trustServerCertificate: true,
    encrypt: false
  }
};

export default async function handler(req, res) {
  if (req.method === 'GET') {
    try {
      const pool = await sql.connect(config);
      const result = await pool.request().query('SELECT * FROM Usuarios');
      await pool.close();
      res.status(200).json(result.recordset);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}
```

### C# (.NET)

```csharp
using System.Data.SqlClient;
using Dapper;

var connectionString = "Server=localhost,1433;Database=master;User Id=sa;Password=Password123!;TrustServerCertificate=True;";

using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

// Criar tabela
await connection.ExecuteAsync(@"
    IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'Usuarios')
    CREATE TABLE Usuarios (
        Id INT PRIMARY KEY IDENTITY(1,1),
        Nome NVARCHAR(100),
        Email NVARCHAR(100)
    )
");

// Inserir dados
var usuario = new { Nome = "João", Email = "joao@example.com" };
await connection.ExecuteAsync(
    "INSERT INTO Usuarios (Nome, Email) VALUES (@Nome, @Email)",
    usuario
);

// Buscar dados
var usuarios = await connection.QueryAsync<Usuario>("SELECT * FROM Usuarios");
foreach (var u in usuarios)
{
    Console.WriteLine($"{u.Id}: {u.Nome} - {u.Email}");
}

public class Usuario
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public string Email { get; set; }
}
```

### Python

```python
import pyodbc
from contextlib import contextmanager

@contextmanager
def get_connection():
    conn = pyodbc.connect(
        'DRIVER={ODBC Driver 17 for SQL Server};'
        'SERVER=localhost,1433;'
        'DATABASE=master;'
        'UID=sa;'
        'PWD=Password123!;'
        'TrustServerCertificate=yes;'
    )
    try:
        yield conn
    finally:
        conn.close()

# Criar tabela
with get_connection() as conn:
    cursor = conn.cursor()
    cursor.execute("""
        IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'Usuarios')
        CREATE TABLE Usuarios (
            Id INT PRIMARY KEY IDENTITY(1,1),
            Nome NVARCHAR(100),
            Email NVARCHAR(100)
        )
    """)
    conn.commit()

# Inserir dados
with get_connection() as conn:
    cursor = conn.cursor()
    cursor.execute(
        "INSERT INTO Usuarios (Nome, Email) VALUES (?, ?)",
        ('João', 'joao@example.com')
    )
    conn.commit()

# Buscar dados
with get_connection() as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM Usuarios")
    for row in cursor.fetchall():
        print(f"{row[0]}: {row[1]} - {row[2]}")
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
   - **Senha**: `Password123!`
   - **Base de dados**: `master` (ou deixe em branco)
4. Clique em **Entrar**

## ⚠️ Notas Importantes

- A senha deve atender aos requisitos de complexidade do SQL Server
- A edição Developer é gratuita apenas para desenvolvimento/teste
- Para produção, considere usar edições licenciadas apropriadas
