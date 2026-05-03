## 1. Criar banco de dados
```sql
CREATE DATABASE;
```
## Como criar um banco de dados chamado empresa?
```sql
CREATE DATABASE empresa;
```
## Como criar uma tabela chamada funcionarios com:
+ id
+ nome
+ salario

```sql
CREATE TABLE funcionarios (
    id SERIAL PRIMARY KEY,
    nome TEXT,
    salario NUMERIC
);
```

## Como criar uma role chamada leitura?
```sql
CREATE ROLE leitura;
```
## Como conceder permissão de SELECT na tabela funcionarios para a role leitura?
```sql
GRANT SELECT ON funcionarios TO leitura;
```
## Como criar um usuário chamado user_leitura com senha?
```sql
CREATE USER user_leitura WITH PASSWORD '123456';
```
## Como associar a role leitura ao usuário user_leitura?
```sql
GRANT leitura TO user_leitura;
```
## Como simular o acesso como user_leitura no PostgreSQL?
```sql
SET ROLE user_leitura;
```
## O que acontece se user_leitura tentar fazer um INSERT na tabela funcionarios?
```sql
INSERT INTO funcionarios (nome, salario)
VALUES ('João', 2000);
```
Ocorre um erro
```sql
ERROR: permission denied for table funcionarios
```
## Como conceder permissão de INSERT para esse usuário (ou role)?
```sql
GRANT INSERT ON funcionarios TO leitura;
ou
GRANT INSERT ON funcionarios TO user_leitura;
```
## Como remover todas as permissões da tabela funcionarios desse usuário?
```sql
REVOKE ALL ON funcionarios FROM user_leitura;
```
