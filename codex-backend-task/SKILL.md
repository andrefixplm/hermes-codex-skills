---
name: codex-backend-task
description: "Templates otimizados para APIs e lógica de backend com Codex CLI"
version: 1.0.0
author: andrefixplm
license: MIT
metadata:
  hermes:
    tags: [Codex, Backend, API, FastAPI, Node.js, Database]
    related_skills: [codex-router, codex-test-generation]
---

# Codex Backend Task

Templates e padrões otimizados para tarefas de backend - APIs, lógica de negócio, models e integrações.

## Quando Usar

- Criar endpoints REST/GraphQL
- Implementar models/schemas de dados
- Lógica de negócio complexa
- Integrações com serviços externos
- Autenticação/autorização
- Jobs/background tasks

## Estrutura de Prompt Recomendada

```
[Contexto da API/Framework]
[Endpoint/Função Objetivo]
[Input/Schema de Dados]
[Lógica de Processamento]
[Output/Response]
[Validações e Erros]
[Autenticação/Autorização]
[Testes]
```

## Templates por Tipo

### 1. Endpoint REST (FastAPI/Express/etc)

```bash
codex exec "Implement: Endpoint [METHOD] [path] para [ação].

Contexto:
- Framework: FastAPI v0.100+ / Express v4+ / etc
- Local: src/routes/[nome].py (ou .js/.ts)
- Autenticação: JWT via middleware existente

Endpoint:
- Método: POST/GET/PUT/DELETE
- Path: /api/v1/[caminho]
- Parâmetros: [path/query/body params]

Request Schema:
```json
{
  "field1": "tipo - validação",
  "field2": "tipo - validação"
}
```

Lógica:
1. [passo 1]
2. [passo 2]
3. [passo 3]

Response:
- Sucesso: [status] + [schema]
- Erros: [status codes] para [cenários]

Validações:
- [regra 1]
- [regra 2]

Autorização:
- Roles permitidas: [lista]
- Ownership check: [sim/não + condição]

Testes:
- Caso feliz
- [cenário de erro 1]
- [cenário de erro 2]

Seguir padrão do arquivo src/routes/auth.py"
```

### 2. Model/Schema de Dados

```bash
codex exec --full-auto "Create: Model [Nome] para [entidade].

Contexto:
- ORM: SQLAlchemy / Prisma / Mongoose / etc
- Local: src/models/[nome].py
- Relações existentes: [listar models relacionados]

Campos:
- id: UUID (primary key, auto)
- [campo1]: [tipo] - [constraints]
- [campo2]: [tipo] - [constraints]
- created_at: datetime
- updated_at: datetime

Relações:
- [model]: [tipo de relação] (one-to-many/many-to-one/etc)
- Cascade: [delete/update rules]

Validações:
- [campo]: [regra de validação]
- [campo]: [regra de validação]

Indexes:
- [campos para indexar] - [motivo]

Methods:
- __repr__ ou toJSON
- [métodos de negócio necessários]"
```

### 3. Service/Controller de Negócio

```bash
codex exec "Implement: Service [Nome] para [funcionalidade].

Contexto:
- Padrão: Service Layer / Repository Pattern
- Local: src/services/[nome].py
- Injeção de dependências: [como funciona no projeto]

Métodos:
1. [nome_metodo]([params]) -> [retorno]
   - Objetivo: [descrição]
   - Passos: [lista de passos]
   - Erros esperados: [lista]

2. [nome_metodo]([params]) -> [retorno]
   - ...

Integrações:
- Database: via [repository/session]
- APIs externas: [nome do serviço]
- Cache: [Redis/memória/etc]

Transações:
- Operações atômicas necessárias: [descrever]
- Rollback em caso de erro: [sim/não]

Logging:
- Nível: INFO/ERROR/etc para [eventos]
- Estrutura: [formato de log]

Restrições:
- Não acessar database diretamente (usar repository)
- Retornar Result/Either pattern (se usado no projeto)
- Tratar todas as exceções conhecidas"
```

### 4. Background Job/Worker

```bash
codex exec "Create: Job [Nome] para [tarefa assíncrona].

Contexto:
- Queue: Celery / Bull / RQ / etc
- Local: src/jobs/[nome].py
- Scheduler: [cron interval/trigger]

Tarefa:
- Objetivo: [descrição clara]
- Input: [parâmetros do job]
- Output: [resultado esperado]

Steps:
1. [passo com retry?]
2. [passo com retry?]
3. [passo]

Retry Policy:
- Máximo de tentativas: [n]
- Backoff: [exponencial/fixed/linear]
- Retry em: [exceções específicas]

Dead Letter:
- Ação após falhas: [log/alert/notificação]

Rate Limiting:
- Concorrência máxima: [n]
- Delay entre jobs: [tempo]

Monitoring:
- Métricas a logar: [duração, sucesso/falha, etc]
- Alertas em: [condições]"
```

## Boas Práticas por Prompt

### Sempre Incluir

1. **Status codes HTTP específicos**
   ```
   "201 Created para sucesso, 409 Conflict para duplicado, 422 para validação"
   ```

2. **Schema de erro padronizado**
   ```
   "Retornar { error: string, details?: object, code: string }"
   ```

3. **Transações/queries específicas**
   ```
   "SELECT ... FOR UPDATE na etapa 2"
   ```

4. **Rate limits/quotas**
   ```
   "Respeitar rate limit de 100 req/min na API externa"
   ```

### Evitar

- ❌ "Cria uma função que faz X" (sem contexto de onde/quando chamar)
- ❌ Ignorar casos de erro
- ❌ Sem especificar formato de resposta

## Verificação Pós-Codex

```
□ Endpoint responde com status codes corretos?
□ Validações cobrem todos os casos?
□ Erros retornam mensagens úteis?
□ Autorização está implementada?
□ Transações são atômicas quando necessário?
□ N+1 queries evitadas?
□ Testes cobrem casos feliz e erro?
□ Documentação (OpenAPI/comments) presente?
```

## Exemplo Completo

```bash
codex exec --full-auto "Implement: Endpoint POST /api/v1/projects para criar projeto.

Contexto:
- FastAPI, Python 3.11
- Local: src/routes/projects.py
- Autenticação: JWT via deps.get_current_user()

Request:
```json
{
  "name": "string, 3-100 chars, required",
  "description": "string, max 500, optional",
  "team_id": "UUID, required"
}
```

Lógica:
1. Validar se user tem acesso à team (verificar TeamMember table)
2. Verificar se já existe projeto com mesmo nome na team (case-insensitive)
3. Criar projeto em transação:
   - Inserir na tabela projects
   - Adicionar user como admin no project_members
4. Invalidar cache de listagem da team

Response:
- 201: { id, name, description, team_id, created_at, role: "admin" }
- 403: { error: "Access denied to team", code: "TEAM_ACCESS_DENIED" }
- 409: { error: "Project name already exists", code: "DUPLICATE_NAME" }
- 422: { error: "Validation failed", details: { field: ["error"] } }

Autorização:
- User deve ser member da team (qualquer role)
- Rate limit: 10 criacoes/minuto por user

Testes:
- Criar projeto com sucesso
- Erro 403 quando user não está na team
- Erro 409 quando nome duplicado
- Erro 422 quando nome muito curto
- Verificar se user fica como admin do projeto

Seguir padrão do endpoint POST /api/v1/teams no mesmo arquivo"
```
