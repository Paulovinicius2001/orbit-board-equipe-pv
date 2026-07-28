# Roteiro de apresentação — OrbitBoard

Duração alvo: 8–12 minutos. Ordem conforme a seção 12 das instruções do trabalho final (Módulo 5).

Preencher os campos `_______` antes da apresentação.

| # | Tópico | Tempo sugerido | Quem fala | Conteúdo |
|---|---|---|---|---|
| 1 | Projeto e integrantes | ~30s | `_______` | Nome "OrbitBoard", proposta (painel didático de projetos/tarefas), nomes da equipe. |
| 2 | Finalidade da aplicação | ~1min | `_______` | Aplicação fornecida (Opção A), objetivo didático: praticar integração full stack (front React ↔ API .NET ↔ Docker). |
| 3 | Arquitetura | ~1min30 | `_______` | Mostrar `docs/arquitetura.md` (diagrama): front-end (Nginx), back-end (Kestrel/.NET 8), dados em memória, rede Docker. |
| 4 | Demonstração da aplicação funcionando | ~2min | `_______` | `docker compose up --build` ao vivo (ou já rodando); navegar dashboard → projetos → tarefas → equipe. |
| 5 | Swagger / documentação dos endpoints | ~1min | `_______` | Abrir `/swagger`, executar um `GET` e um `POST` ao vivo. |
| 6 | Docker Compose, portas e variáveis | ~1min | `_______` | Mostrar `docker-compose.yml` e `.env.example`; explicar mapeamento de portas (8080→5200, 80→5173) e `CORS_ORIGINS`. |
| 7 | Testes e evidências | ~1min | `_______` | Mostrar `docs/evidencias-testes.md` e os prints/logs coletados. |
| 8 | Ajustes técnicos realizados pela equipe | ~1min30 | `_______` | CORS configurável via env var (antes hardcoded), porta interna do backend ajustada para 8080, CI/CD simples adicionado. Ver `docs/arquitetura.md#ajustes-técnicos-realizados`. |
| 9 | Dificuldades encontradas e como foram resolvidas | ~1min | `_______` | Puxar da tabela em `docs/evidencias-testes.md`. |
| 10 | Contribuição de cada integrante | ~30s | `_______` | Ver README principal, seção "Contribuição da equipe". |

## Checklist antes de apresentar
- [ ] `docker compose up --build` testado na máquina que vai apresentar (não só na que desenvolveu).
- [ ] Swagger acessível e testado ao vivo.
- [ ] Prints/logs de `docs/evidencias/` atualizados.
- [ ] README principal revisado (README completo, seção 7 das instruções).
- [ ] Ensaio cronometrado (8–12 min).
