# Arquitetura — OrbitBoard

## Visão geral

OrbitBoard é uma aplicação full stack didática para acompanhamento de projetos, tarefas e equipe. É composta por três camadas: front-end, back-end/API e dados (em memória), orquestradas via Docker Compose.

```mermaid
flowchart LR
    subgraph Navegador
        U[Usuário]
    end

    subgraph "Container: frontend (Nginx)"
        FE[React 18 + Vite<br/>build estático servido pelo Nginx<br/>porta 80 → host 5173]
    end

    subgraph "Container: backend (Kestrel)"
        BE[ASP.NET Core 8 Web API<br/>porta 8080 → host 5200]
        SW[Swagger / OpenAPI]
        MW[Middleware de exceções<br/>ProblemDetails]
        SVC[WorkspaceService<br/>dados em memória]
    end

    U -- "HTTP :5173" --> FE
    U -- "HTTP :5200/swagger" --> SW
    FE -- "fetch JSON, CORS<br/>HTTP :5200/api/*" --> BE
    BE --- MW
    BE --- SVC
    SW --- BE
```

## Camadas

### Front-end
- **Tecnologia**: React 18 + Vite, servido em produção por Nginx (imagem `nginx:alpine`) a partir do build estático (`npm run build` → `dist/`).
- **Responsabilidade**: dashboard, telas de projetos/tarefas/equipe, formulários, tratamento de estados de carregamento/sucesso/erro.
- **Comunicação com a API**: `src/api/client.js` centraliza a URL base (`VITE_API_URL`, definida em build-time) e a interpretação de respostas `ProblemDetails`.

### Back-end / API
- **Tecnologia**: ASP.NET Core 8 (Web API), Swagger/OpenAPI via Swashbuckle.
- **Organização**: Controllers → Services (`WorkspaceService`) → Models, com DTOs de entrada/saída e middleware global de exceções convertendo erros de negócio em respostas `ProblemDetails` (400/404/409).
- **CORS**: liberado apenas para a origem do front-end, configurável via variável de ambiente `CORS_ORIGINS` (ver `docs/contrato-api.md`).

### Dados
- Mantidos **em memória** (`WorkspaceService`), recriados a cada reinício da API. Escolha deliberada do trabalho: o foco é a integração HTTP/JSON, não a persistência (permitido pela seção 10 das instruções do trabalho).

### Infraestrutura (Docker)
- `backend/OrbitBoard.Api/Dockerfile`: build multi-stage (SDK 8 → runtime ASP.NET 8), escuta em `8080` dentro do container.
- `frontend/Dockerfile`: build multi-stage (Node 20 → Nginx `alpine`), a URL da API é embutida no build via `ARG VITE_API_URL`.
- `docker-compose.yml` (raiz): sobe os dois serviços em uma rede bridge dedicada (`orbitboard`), com portas e variáveis configuráveis via `.env` (ver `.env.example`).

## Ajustes técnicos realizados
- CORS do backend deixou de ser fixo (`http://localhost:5173` hardcoded) e passou a ser configurável via `CORS_ORIGINS`, lido em `Program.cs` — necessário para que o valor publicado no host pelo Compose (`FRONTEND_PORT`) continue batendo com a política de CORS.
- Porta interna do backend ajustada para `8080` (padrão da imagem `aspnet:8.0`), mapeada para `5200` no host via Compose, mantendo compatibilidade com o Swagger e os exemplos do `backend/README.md`.
