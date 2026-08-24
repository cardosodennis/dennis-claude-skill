---
name: vault-workflow-setup
description: Runbook para reconfigurar o Claude Code do zero numa máquina nova, restaurando acesso ao vault Obsidian, o CLAUDE.md global, os MCP servers, os plugins e as convenções de trabalho do Dennis. Use quando o Dennis pedir para configurar uma máquina nova, migrar o setup ou perguntar "como reconfigurar meu ambiente".
---

# Vault Workflow Setup — bootstrap de máquina nova

Runbook autocontido. Segue os passos na ordem, cada um é independente e pode ser pulado se já estiver feito.

## 1. Clonar o vault Obsidian

```bash
git clone https://github.com/cardosodennis/obsidian-vault.git ~/Documents/obsidian
```

O Claude Code deve ser aberto com `cwd` dentro dessa pasta (`~/Documents/obsidian`) para herdar o `CLAUDE.md` do projeto e para o sistema de memória automática (escopado por hash do path do projeto) funcionar.

## 2. Restaurar o `~/CLAUDE.md` (instruções globais)

Esse arquivo fica em `~/CLAUDE.md` (fora do repositório do vault) e carrega em qualquer sessão do Claude Code, independente do projeto. Copiar o conteúdo abaixo para lá, ajustando se o conteúdo do `~/CLAUDE.md` atual já tiver mudado (esse runbook pode ficar desatualizado, o `~/CLAUDE.md` da máquina antiga é a fonte de verdade mais recente):

```markdown
# CLAUDE.md

Contexto: Dennis Cardoso, Data Engineer no Nubank, time Growth/Marketing Brasil, foco em Premium Tiers (Nubank+/Ultravioleta).

Repos-chave: ~/dev/nu/itaipu (Scala/Spark), ~/dev/nu/premium-tiers-growth-job-repo (multi-repo), ~/NubankGrowth (Python/Databricks).

Ver o `~/CLAUDE.md` completo da máquina anterior para as seções de build/test do Itaipu, regras de Spark multi-tenant, convenções Scala, comandos de staging do job-repo e domínio Nubank+. Esse runbook não duplica esse conteúdo técnico porque ele muda com o código, não com a máquina — a fonte de verdade é sempre o `~/CLAUDE.md` mais recente, versionado à parte (ver seção 6).
```

> Nota: o `~/CLAUDE.md` real é grande e específico de Itaipu/job-repo. Prático: antes de trocar de máquina, copiar o `~/CLAUDE.md` atual para dentro do vault (ex: `98-Documentation/claude-md-backup.md`) só pra ter cópia versionada. Ver seção 6.

## 3. Registrar o marketplace de skills pessoais

```bash
# dentro do Claude Code
/plugin marketplace add cardosodennis/dennis-claude-skill
/install-plugin dennis-skills@dennis-skills
```

Isso traz os skills `jira-task-sync`, `daily-check`, `daily-pitch`, `archive-done`, `1on1-report`, `th-async` e este próprio `vault-workflow-setup`.

## 4. Registrar os outros marketplaces usados

```bash
/plugin marketplace add nubank/ai-agents-plugins
/plugin marketplace add nubank/ai-agents-plugins-tmp
/plugin marketplace add nubank/ai-agents-plugins-guild
/plugin marketplace add kepano/obsidian-skills
```

Depois habilitar (via `/plugin` ou editando `~/.claude/settings.json` → `enabledPlugins`):
- `itaipu@nubank-ai-agents-plugins`
- `multi-repos@nubank-ai-agents-plugins`
- `uv-offers-pipeline-counselor@nubank-ai-agents-plugins`
- `uv-pipeline-data-mapper@nubank-ai-agents-plugins`
- `pipeline-skills@nubank-ai-agents-plugins`
- `career-mcp@nubank-ai-agents-plugins`
- `setup-atlassian-jira-rest-credentials@nubank-ai-agents-plugins-guild`
- `obsidian@obsidian-skills`
- `dennis-skills@dennis-skills`
- `figma@claude-plugins-official`, `superpowers@claude-plugins-official`, `commit-commands@claude-plugins-official`, `slack@claude-plugins-official` (marketplace oficial, já vem disponível)

## 5. Reconfigurar os MCP servers

Rodar `claude mcp add` para cada um (credenciais/OAuth são pedidas na primeira execução, não ficam neste arquivo):

```bash
# Atlassian (Confluence + Jira) — usar o skill setup-atlassian-jira-rest-credentials se disponível
claude mcp add atlassian -- npx -y mcp-remote https://mcp.atlassian.com/v1/mcp

# Glean (busca interna Nubank)
claude mcp add --transport http glean_default https://nubank-prod-be.glean.com/mcp/default

# Google Workspace (Gmail, Calendar, Docs, Sheets, Slides)
claude mcp add google-workspace -- node ~/dev/workspace/workspace-server/dist/index.js

# Databricks notebooks
claude mcp add databricks-notebooks -- ~/dev/nu/databricks-notebooks-mcp/.venv/bin/python -m databricks_notebooks_mcp serve

# Nubank internal CLI bridge
claude mcp add nu-mcp -- ~/dev/nu/nu-mcp/run.sh

# Clojure REPL via nu CLI
claude mcp add clojure -- nu mcp server clojure

# Miro
claude mcp add --transport http miro https://mcp.miro.com/

# IntelliJ IDEA (plugin precisa estar rodando na porta local)
claude mcp add --transport http idea http://127.0.0.1:64342/stream
```

Repositórios que precisam existir localmente antes desses comandos funcionarem: `~/dev/nu/nu-mcp`, `~/dev/nu/databricks-notebooks-mcp` (com `.venv` criado), `~/dev/workspace/workspace-server` (com `npm install`/build feito). Sem esses clones, comentar/pular o respectivo `mcp add`.

> **Atlassian endpoint**: usar `https://mcp.atlassian.com/v1/mcp` (Streamable HTTP), não `.../v1/sse` — o SSE transport é descontinuado após 30/06/2026.

## 6. Backup do `~/CLAUDE.md` (fazer isso ANTES de trocar de máquina, não depois)

Sempre que o `~/CLAUDE.md` mudar de forma relevante, copiar o conteúdo pra dentro do vault versionado, por exemplo `98-Documentation/claude-md-backup.md`, com a data no frontmatter. Assim a seção 2 deste runbook sempre tem uma cópia real e atualizada pra restaurar, em vez de um resumo genérico.

## 7. Convenções de trabalho a restaurar (não vêm sozinhas na máquina nova)

O sistema de memória automática do Claude Code é escopado por hash do caminho do projeto (`~/.claude/projects/<hash>/memory/`). Numa máquina nova, ele nasce vazio mesmo clonando o vault no mesmo path. As convenções abaixo precisam ser recriadas manualmente (pedir pro Claude ler este bloco e gerar as memórias correspondentes) ou, melhor, deixadas como está hoje: vivendo dentro do próprio vault, não só em memória.

**Regras fixas de estilo e comportamento (aplicar sempre, independente de memória):**
- Responder sempre em português brasileiro.
- Nunca usar travessão (—) ou hífen como pontuação em textos em português. Substituir por vírgula, parênteses ou reestruturar a frase.
- Standup diário usa seções em português "O que fiz ontem / O que vou fazer hoje / Avisos", nunca formato com emojis por bullet.
- Ser proativo é antecipar risco e trazer análise, não assumir execução de tarefas que são do Dennis ou de outra pessoa.
- Ao editar documentos do Confluence que outra pessoa também edita (ex: docs do Artur Reis), só adicionar linhas, nunca sobrescrever o que a outra pessoa já preencheu, validar antes de aplicar.
- Checkpoint de "onde parei" numa task/projeto pausado vira uma seção `## 📍 Checkpoint` dentro da própria nota do vault que já rastreia aquela task (callout `> [!note] Checkpoint DD/MM/AAAA`), nunca um arquivo de memória separado. Ver exemplo em `02-Work/Nubank/Projects/2026/Croma/Dev/tracker-deprecacao-dynamic-lists-pr184618.md`.

**Estrutura e regras do vault** (resumo, ver `personal-knowledge-base/` na raiz pra estrutura completa e atualizada):
- `Tasks/tasks.md` é a fonte única de tasks, status por tag inline (`#task/focus`, `#task/next`, `#task/backlog`), nunca mover entre arquivos.
- `Home.md` é o dashboard central.
- Projetos com ciclo de vida ficam em `02-Work/Nubank/Projects/YYYY/[projeto]/`.
- Nomes de arquivo sem acento, sem espaço, com hífen.
- Todo arquivo precisa de frontmatter com `tags` e `date`.
- Nunca criar arquivos fora da estrutura de pastas definida, nunca deletar sem perguntar antes.

Depois de rodar este runbook numa máquina nova, pedir pro Claude reler `98-Documentation/` e os arquivos de `Tasks/tasks.md` e `Home.md` pra reconstruir contexto de tasks em andamento, isso é suficiente porque o vault já é a fonte de verdade.
