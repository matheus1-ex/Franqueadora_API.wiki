### 1. Requisitos Prévios

- .NET 10 SDK instalado.
- VS Code ou Visual Studio 2022+.

### 2. Connection String

Garanta que a chave **DefaultConnection** no arquivo **appsettings.json** e **appsettings.Development.json** esteja com o caminho correto do seu arquivo SQLite:

```
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=franqueadora.db"
  }
}
```
**Nota para execução em ambientes sincronizados (OneDrive):** Caso utilize sincronização em nuvem, prefira especificar caminhos fora de diretórios sincronizados para evitar erros de arquivo bloqueado (SQLite Error 5: 'database is locked').

## 3. Rodando a Aplicação

1. Restaure as dependências:
```
dotnet restore
```

2. Execute as migrations para criar a estrutura do banco:
```
dotnet ef database update
```

3. Inicie o servidor HTTP:
```
dotnet run
```

4. Acesse o Swagger no navegador:

**http://localhost:5000/swagger** ou **https://localhost:5001/swagger**.