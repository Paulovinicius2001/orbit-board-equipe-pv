# OrbitBoard

Painel didático de acompanhamento de projetos, tarefas e equipe — trabalho final do Módulo 5 (Integração Full Stack), desenvolvido a partir da aplicação base fornecida pelo docente (Opção A).

## Integrantes da equipe

| Nome | GitHub | Contribuição |
|---|---|---|
| `_______` | [@Paulovinicius2001](https://github.com/Paulovinicius2001) | `_______` |

_Atualizar com o nome completo e a contribuição de cada integrante antes da entrega (seção 7 e 12.10 das instruções do trabalho)._

## Descrição e objetivo didático

OrbitBoard permite cadastrar projetos e tarefas, atribuí-los a integrantes de uma equipe e acompanhar o progresso pelo dashboard. O objetivo do trabalho não é o produto em si, mas demonstrar, na prática, a integração entre front-end, back-end/API e infraestrutura conteinerizada: comunicação HTTP/JSON, CORS, variáveis de ambiente, Docker/Docker Compose e organização de repositório com Git/GitHub.

## Arquitetura resumida

- **Front-end**: React 18 + Vite, servido em produção por Nginx.
- **Back-end/API**: ASP.NET Core 8, dados em memória, Swagger/OpenAPI, respostas de erro padronizadas (`ProblemDetails`).
- **Infraestrutura**: containers Docker para front e back, orquestrados via `docker-compose.yml`, em rede dedicada.

Diagrama completo e decisões técnicas: [`docs/arquitetura.md`](docs/arquitetura.md).

## Tecnologias utilizadas

- .NET 8 / ASP.NET Core, Swashbuckle (Swagger)
- React 18, Vite, React Router
- Docker, Docker Compose, Nginx
- GitHub Actions (CI)

## Como executar

### Localmente (sem Docker)

Backend (a partir de `backend/`):
```bash
dotnet restore OrbitBoard.Api.sln
dotnet run --project OrbitBoard.Api
```

Frontend (a partir de `frontend/`, em outro terminal):
```bash
npm install
npm run dev
```

Detalhes e variáveis específicas de cada camada: [`backend/README.md`](backend/README.md) e [`frontend/README.md`](frontend/README.md).

### Via Docker Compose (recomendado)

A partir da raiz do repositório:
```bash
cp .env.example .env
docker compose up --build
```

Para derrubar:
```bash
docker compose down
```

## URLs de acesso

| Serviço | URL |
|---|---|
| Front-end | http://localhost:5173 |
| Front-end (health check) | http://localhost:5173/health |
| Back-end/API | http://localhost:5200 |
| Swagger | http://localhost:5200/swagger |
| Back-end (health check) | http://localhost:5200/health |

## Endpoints principais da API

Resumo — contrato completo com exemplos de request/response em [`docs/contrato-api.md`](docs/contrato-api.md).

| Recurso | Endpoints |
|---|---|
| Dashboard | `GET /api/dashboard` |
| Projetos | `GET/POST /api/projects`, `GET/PUT/DELETE /api/projects/{id}` |
| Tarefas | `GET/POST /api/tasks`, `GET/PUT/DELETE /api/tasks/{id}`, `PATCH /api/tasks/{id}/status` |
| Equipe | `GET /api/team-members` |

## Variáveis de ambiente

Definidas em [`.env.example`](.env.example) (raiz, usado pelo Docker Compose) e [`frontend/.env.example`](frontend/.env.example) (uso local sem Docker).

| Variável | Onde | Descrição |
|---|---|---|
| `BACKEND_PORT` | raiz | Porta publicada no host para o backend (padrão `5200`). |
| `FRONTEND_PORT` | raiz | Porta publicada no host para o frontend (padrão `5173`). |
| `VITE_API_URL` | frontend | URL da API usada pelo frontend (embutida em build-time). |
| `CORS_ORIGINS` | backend | Origem(ns) permitida(s) pelo CORS da API, separadas por vírgula. |

## Evidências e testes

Roteiro de testes manuais, logs de containers e prints de validação: [`docs/evidencias-testes.md`](docs/evidencias-testes.md).

Roteiro da apresentação técnica: [`docs/roteiro-apresentacao.md`](docs/roteiro-apresentacao.md).

## Fluxo de trabalho Git da equipe

Como o repositório da equipe foi configurado a partir do repositório do docente (remotos `origin`/`upstream`), regras de branches e Pull Requests: [`docs/git-workflow.md`](docs/git-workflow.md).
