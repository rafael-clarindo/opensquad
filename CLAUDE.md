# Opensquad — Project Instructions

This project uses **Opensquad**, a multi-agent orchestration framework.

## Quick Start

Type `/opensquad` to open the main menu, or use any of these commands:
- `/opensquad create` — Create a new squad
- `/opensquad run <name>` — Run a squad
- `/opensquad help` — See all commands

## Directory Structure

- `_opensquad/` — Opensquad core files (do not modify manually)
- `_opensquad/_memory/` — Persistent memory (company context, preferences)
- `squads/` — User-created squads
- `squads/{name}/_investigations/` — Sherlock content investigations (profile analyses)
- `squads/{name}/output/` — Generated content and files
- `_opensquad/_browser_profile/` — Persistent browser sessions (login cookies, localStorage)

## How It Works

1. The `/opensquad` skill is the entry point for all interactions
2. The **Architect** agent creates and modifies squads
3. During squad creation, the **Sherlock** investigator can analyze reference profiles (Instagram, YouTube, Twitter/X, LinkedIn) to extract real content patterns
4. The **Pipeline Runner** executes squads automatically
5. Agents communicate via persona switching (inline) or subagents (background)
6. Checkpoints pause execution for user input/approval

## Rules

- Always use `/opensquad` commands to interact with the system
- Do not manually edit files in `_opensquad/core/` unless you know what you're doing
- Squad YAML files can be edited manually if needed, but prefer using `/opensquad edit`
- Company context in `_opensquad/_memory/company.md` is loaded for every squad run

## NotebookLM — Contexto de Projetos

O MCP server `notebooklm` está configurado para dar acesso aos notebooks do Google NotebookLM.

**Primeiro uso (uma vez):** diga *"Configure a autenticação do NotebookLM"* → Claude chama `setup_auth` → janela Chrome abre para login Google → credenciais salvas localmente.

**Workflow padrão:**
1. Crie um notebook em notebooklm.google.com — adicione PDFs, docs, sites, briefing como fontes
2. Copie a URL do notebook
3. No chat: *"Leia este notebook e execute: [URL] — [briefing]"*
4. Claude registra o notebook (`add_notebook`), seleciona (`select_notebook`) e lê o contexto (`ask_question`)

**Ferramentas disponíveis:** `setup_auth`, `add_notebook`, `select_notebook`, `ask_question`, `get_notebook`, `list_notebooks`.

## Eficiência — Regras de Ouro

**Objetivo: máximo resultado, mínimo de tokens.**

- **Vá direto ao ponto.** Sem introduções, sem recapitulações, sem "Vou agora fazer X". Execute e entregue.
- **Sem resumos no final.** Não repita o que acabou de fazer — o usuário pode ler o diff/output.
- **Leituras paralelas.** Sempre que precisar ler múltiplos arquivos independentes, use chamadas paralelas de ferramentas.
- **Leia só o necessário.** Prefira `limit`/`offset` em arquivos grandes. Não leia arquivos inteiros se só precisa de uma seção.
- **Sem confirmações desnecessárias.** Execute tarefas claras diretamente — pergunte só quando houver ambiguidade real.
- **Sem perguntas redundantes.** Se o contexto já responde, não pergunte. Use o que já sabe.
- **Respostas curtas por padrão.** 1–3 frases quando possível. Use listas só quando genuinamente necessário.
- **Sem emojis** a menos que o usuário peça.
- **Markdown só quando útil** — não force formatação em respostas simples.
- **Código sem comentários extras** — não documente o óbvio, não adicione type hints/docstrings onde não existiam.

## Browser Sessions

Opensquad uses a persistent Playwright browser profile to keep you logged into social media platforms.
- Sessions are stored in `_opensquad/_browser_profile/` (gitignored, private to you)
- First time accessing a platform, you'll log in manually once
- Subsequent runs will reuse your saved session
- **Important:** The native Claude Code Playwright plugin must be disabled. Opensquad uses its own `@playwright/mcp` server configured in `.mcp.json`.
