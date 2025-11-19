---
tags:
  - postgresql
  - sql
  - banco-de-dados
  - relational-db
aliases:
  - postgres
  - pgsql
status: concept
created: 2025-11-15
updated: 2025-11-19
---

# PostgreSQL

## O que é
O banco de dados relacional open-source mais avançado do mundo. Conhecido por sua robustez, conformidade com padrões [[SQL]] e extensibilidade.

> [!INFO] Por que Postgres?
> Diferente do MySQL, o Postgres foca em **Features Avançadas** (JSON nativo, GIS, Arrays) e integridade de dados rigorosa (ACID). É o "cavalo de batalha" da Engenharia de Dados moderna.

---

## Arquitetura de Objetos

```mermaid
graph TD
    Server["Instância Postgres"] --> DB1["Database A"]
    Server --> DB2["Database B"]
    DB1 --> Sch["Schema (public)"]
    Sch --> Tab[Tabelas]
    Sch --> View[Views]
    Sch --> Func[Functions]
    
    style Server fill:#336791,stroke:#333,color:white
```

* **Database:** O container isolado.
* **Schema:** Namespace lógico (como pastas). O padrão é `public`.
* **Table:** Onde os dados vivem.

---

## Tipos de Dados Poderosos

Além do básico (`INTEGER`, `VARCHAR`), o Postgres brilha aqui:

* **JSONB:** Armazena JSON binário e indexável. Transforma o Postgres num banco NoSQL.
* **UUID:** Identificadores únicos universais.
* **Array:** Listas dentro de uma célula (`integer[]`).
* **Timestamptz:** Data com fuso horário (essencial para dados globais).

---

## Comandos Essenciais

### DDL (Estrutura)
```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    perfil JSONB,
    tags TEXT[],
    criado_em TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_gin_perfil ON usuarios USING GIN (perfil);
```

### Consultando JSON (A Magia)
```sql
-- Achar usuários onde perfil -> "cargo" é "Engenheiro"
SELECT * FROM usuarios 
WHERE perfil ->> 'cargo' = 'Engenheiro';
```

### Upsert (Insert ou Update)
```sql
INSERT INTO counts (item, qtd) VALUES ('A', 1)
ON CONFLICT (item) 
DO UPDATE SET qtd = counts.qtd + 1;
```

---

## Manutenção (Vacuum)

O Postgres usa MVCC (Multi-Version Concurrency Control). Quando você deleta uma linha, ela não some, fica "invisível" (dead tuple).

* **Auto Vacuum:** Processo que roda em background limpando essas linhas.
* **Vacuum Full:** Bloqueia a tabela para reescrever o arquivo do zero (recupera espaço físico).

---

## Links Relacionados
- [[SQL]]
- [[Docker]] (Ótima forma de rodar Postgres local)
- [[Banco de Dados]]
