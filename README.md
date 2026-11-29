# Hermes Agent Perfis

Repositório dos perfis do Hermes Agent usados para orquestração de desenvolvimento via Kanban.

## Perfis incluídos

| Perfil | Papel |
|--------|-------|
| `orquestrador` | Orquestrador do Kanban — decompõe metas em tarefas, roteia para especialistas, não executa código |
| `backend-dev` | Engenheiro de backend — APIs, banco de dados, integrações |
| `frontend-dev` | Engenheiro de frontend — interfaces, consumo de API, componentes |
| `qa-engineer` | Engenheiro de QA — testes, validação de comportamento, qualidade |
| `devops-engineer` | DevOps — Docker, PostgreSQL, CI/CD, variáveis de ambiente, deploy |
| `ui-ux-designer` | Designer de UI/UX — wireframes, design system, prototipagem, acessibilidade |
| `stakeholder` | Stakeholder do produto — visão, priorização, critérios de aceite, validação de entregas |
| `dev-fullstack-senior` | Fullstack sênior — análise de arquitetura, refatoração, revisão técnica |
| `pentester` | Pentester — testes de intrusão, superfície de ataque, relatórios de vulnerabilidade |

## Como usar

Cada perfil tem seu próprio `SOUL.md` (identidade, princípios, regras de handoff) e `config.yaml` (toolsets habilitados).

Exemplo de uso via CLI:

```powershell
hermes kanban create "Criar tela de login" --tenant meu-projeto --assignee frontend-dev
hermes -p backend-dev chat -q "Implementar endpoint POST /auth/login"
```

## Regra de parent-gating

Todas as decomposições de tarefas devem usar `--parent` / `kanban_link` para encadear dependências. Card filho só sai de `todo` quando o pai chega a `done`, garantindo execução sequencial (1 card por vez).

## Local dos perfis no Hermes

`C:\Users\Diego\AppData\Local\hermes\profiles\<nome>\`

Este repositório é uma cópia de backup/versionamento desses perfis.
