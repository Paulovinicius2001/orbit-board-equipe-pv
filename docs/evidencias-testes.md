# Testes e evidências — OrbitBoard

## Como executar antes de testar

```bash
cp .env.example .env
docker compose up --build
```
- Front-end: http://localhost:5173
- Back-end: http://localhost:5200
- Swagger: http://localhost:5200/swagger
- Health checks: http://localhost:5200/health e http://localhost:5173/health

## Evidência automática já registrada (smoke test de integração)

Executado em 2026-07-27 ao validar a Fase 3 do plano (`docker compose up --build`):

- `docs/evidencias/logs-backend-fase3-smoke-test.txt` — log de subida do backend, sem erros.
- `docs/evidencias/logs-frontend-fase3-smoke-test.txt` — log de subida do Nginx, sem erros.
- Checagens via curl, todas com sucesso:
  - `GET /health` (backend) → `200 { "status": "healthy", "service": "OrbitBoard.Api", ... }`
  - `GET /swagger/index.html` → `200`
  - `GET /health` (frontend) → `200 { "status": "healthy", "service": "orbitboard-frontend" }`
  - `GET /` (frontend) → `200`
  - `OPTIONS /api/projects` com `Origin: http://localhost:5173` → `204`, `Access-Control-Allow-Origin: http://localhost:5173` (CORS funcionando com origem configurável)
  - `GET /api/projects` → `200` com dados reais em JSON

Essa evidência cobre a integração de infraestrutura (containers + rede + CORS). **Falta** o roteiro abaixo, que precisa ser feito manualmente pela equipe com o navegador (prints e DevTools), pois exige interação visual.

## Roteiro de testes manuais (a fazer pela equipe, com prints)

Baseado nos fluxos já descritos em `frontend/README.md`. Para cada passo, salvar um print em `docs/evidencias/` com nome descritivo (ex.: `01-dashboard.png`) e linkar abaixo.

1. Abrir o dashboard (`http://localhost:5173`) e conferir as métricas. → `[ ]` print
2. Criar um projeto válido pela tela de Projetos. → `[ ]` print
3. Tentar criar outro projeto com o mesmo nome e observar o erro `409` exibido na interface. → `[ ]` print
4. Criar uma tarefa associada a um projeto. → `[ ]` print
5. Filtrar tarefas por status e prioridade no quadro de Tarefas. → `[ ]` print
6. Alterar o status de uma tarefa pelo quadro (drag/botão, conforme a UI). → `[ ]` print
7. Editar e excluir uma tarefa. → `[ ]` print
8. Tentar excluir um projeto que ainda possui tarefas e observar o erro de conflito (`409`). → `[ ]` print
9. Parar o backend (`docker compose stop backend`) e observar o tratamento de falha no frontend (estado de erro). → `[ ]` print
10. Abrir o Swagger (`/swagger`) e executar manualmente pelo menos um `GET` e um `POST`. → `[ ]` print
11. Abrir o DevTools do navegador (aba Network) durante a criação de uma tarefa e capturar o request/response JSON trocado com a API. → `[ ]` print

## Erros encontrados e correções aplicadas

| Data | Problema | Causa | Correção |
|---|---|---|---|
| 2026-07-27 | `curl http://localhost:5173/health` retornava o `index.html` do Vite em vez do JSON do Nginx | Processo `npm run dev` (Fase 0) ficou pendurado ocupando a porta 5173 mesmo após ser finalizado — o container do Nginx subiu em paralelo na mesma porta e o SO roteou a chamada para o processo antigo | Processo Node antigo finalizado manualmente (`Stop-Process`); reforça a importância de conferir `netstat`/`docker ps` antes de comparar comportamento local vs. containerizado |

_Adicionar aqui os problemas encontrados durante os testes manuais do roteiro acima, e como cada um foi corrigido — essa lista alimenta diretamente o item "dificuldades encontradas" da apresentação (ver `docs/roteiro-apresentacao.md`)._

## Logs dos containers (capturar durante os testes manuais)

```bash
docker compose logs backend > docs/evidencias/logs-backend.txt
docker compose logs frontend > docs/evidencias/logs-frontend.txt
```
