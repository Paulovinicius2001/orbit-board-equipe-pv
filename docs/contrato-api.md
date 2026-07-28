# Contrato da API — OrbitBoard

Base URL local: `http://localhost:5200` · Swagger: `http://localhost:5200/swagger` · Health: `http://localhost:5200/health`

Todas as respostas são em JSON. Erros seguem o padrão [`ProblemDetails`](https://www.rfc-editor.org/rfc/rfc7807) (RFC 7807), gerado pelo `ExceptionHandlingMiddleware`.

## Dashboard

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/dashboard` | Métricas gerais (projetos, tarefas, atrasos) + tarefas recentes + distribuição por status. |

Exemplo de resposta:
```json
{
  "totalProjects": 3,
  "activeProjects": 2,
  "totalTasks": 5,
  "completedTasks": 1,
  "overdueTasks": 0,
  "recentTasks": [ { "id": "...", "title": "...", "status": "Backlog" } ],
  "tasksByStatus": { "Backlog": 2, "InProgress": 1, "Review": 1, "Done": 1 }
}
```

## Projetos (`/api/projects`)

| Método | Endpoint | Body | Sucesso | Erros |
|---|---|---|---|---|
| GET | `/api/projects` | — | 200 | — |
| GET | `/api/projects/{id}` | — | 200 | 404 |
| POST | `/api/projects` | `CreateProjectRequest` | 201 | 400, 409 (nome duplicado) |
| PUT | `/api/projects/{id}` | `UpdateProjectRequest` | 200 | 400, 404 |
| DELETE | `/api/projects/{id}` | — | 204 | 409 (projeto com tarefas) |

`CreateProjectRequest` / `UpdateProjectRequest`:
```json
{
  "name": "Portal de Aprendizagem",
  "description": "Plataforma para organizar trilhas e conteúdos.",
  "status": "Planning",
  "startDate": "2026-07-01",
  "dueDate": "2026-09-01",
  "ownerId": "GUID_DO_INTEGRANTE"
}
```
Validações: `name` (3–80 caracteres), `description` (10–500), `ownerId` obrigatório. `status` ∈ `Planning | Active | OnHold | Completed`.

## Tarefas (`/api/tasks`)

| Método | Endpoint | Body | Sucesso | Erros |
|---|---|---|---|---|
| GET | `/api/tasks` | filtros em query string | 200 | — |
| GET | `/api/tasks/{id}` | — | 200 | 404 |
| POST | `/api/tasks` | `CreateWorkItemRequest` | 201 | 400, 404 (projeto/responsável inexistente) |
| PUT | `/api/tasks/{id}` | `UpdateWorkItemRequest` | 200 | 400, 404 |
| PATCH | `/api/tasks/{id}/status` | `ChangeWorkItemStatusRequest` | 200 | 404 |
| DELETE | `/api/tasks/{id}` | — | 204 | 404 |

Filtros aceitos em `GET /api/tasks` (query string): `projectId`, `status`, `priority`, `assigneeId`, `search`.

`CreateWorkItemRequest`:
```json
{
  "projectId": "GUID_DO_PROJETO",
  "title": "Revisar experiência de cadastro",
  "description": "Validar mensagens, navegação e estados de erro.",
  "status": "Backlog",
  "priority": "High",
  "assigneeId": "GUID_DO_INTEGRANTE",
  "dueDate": "2026-08-20",
  "estimatedHours": 8
}
```
Validações: `title` (3–120), `description` (5–800), `estimatedHours` (1–200). `status` ∈ `Backlog | InProgress | Review | Done`. `priority` ∈ `Low | Medium | High | Critical`.

`ChangeWorkItemStatusRequest`:
```json
{ "status": "InProgress" }
```

## Equipe (`/api/team-members`)

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/team-members` | Lista os integrantes disponíveis para atribuição de projetos/tarefas. |

## Health check

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/health` | `{ "status": "healthy", "service": "OrbitBoard.Api", "utcTime": "..." }` |

## Erros (ProblemDetails)

| Código | Quando ocorre | Exemplo |
|---|---|---|
| 400 | Falha de validação de Data Annotations | `{ "title": "One or more validation errors occurred.", "status": 400, "errors": { "Name": ["..."] } }` |
| 404 | Recurso não encontrado (`NotFoundException`) | `{ "title": "Projeto não encontrado.", "status": 404 }` |
| 409 | Conflito de negócio (`ConflictException`) — nome de projeto duplicado, exclusão de projeto com tarefas | `{ "title": "Já existe um projeto com este nome.", "status": 409 }` |
| 500 | Erro não tratado | `{ "title": "Erro interno no servidor.", "status": 500 }` |

## CORS

A origem permitida é configurável via variável de ambiente `CORS_ORIGINS` (lista separada por vírgula) ou `Cors:AllowedOrigins` no `appsettings.json`. Padrão: `http://localhost:5173`. Ver `docker-compose.yml` e `.env.example` na raiz do repositório.
