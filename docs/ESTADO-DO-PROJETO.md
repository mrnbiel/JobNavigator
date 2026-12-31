# Estado do projeto

Última atualização: 30/12/2026 (análise inicial do repositório, sem alterações no código)

## O que é

Fork/adaptação do JobNavigator (https://github.com/vesaias/JobNavigator, licença MIT):
sistema self-hosted que busca vagas, pontua compatibilidade com o currículo usando IA,
adapta currículo e carta de apresentação, acompanha candidaturas e alerta no Telegram.

## O que já existe no repositório original

- Busca: páginas de carreiras (Playwright + 13 sistemas ATS), JobSpy (LinkedIn, Indeed,
  ZipRecruiter, Google Jobs), extensão do Chrome e vários boards internacionais.
- IA: Claude API/CLI, Codex CLI, Antigravity CLI (Gemini), OpenAI, OpenRouter,
  Ollama e LM Studio, com provedor de fallback e modelo por função
  (pontuação, adaptação de currículo, carta, autofill, e-mail).
- Currículos: editor estruturado, importação de PDF, adaptação por vaga com revisão,
  8 templates em PDF e exportação Word.
- Acompanhamento: etapas de candidatura, notas, entrevistas, estatísticas,
  detecção de respostas no Gmail e alertas no Telegram.
- Stack: backend Python, frontend React/Vite, Docker Compose, testes pytest + Vitest + Playwright.

## Lacunas para o uso no Brasil

- Sem fontes brasileiras: não há Gupy, InfoJobs, Catho, Vagas.com nem Programathor.
- Interface e textos em inglês.
- Sem provedor Gemini API direto nem Groq (o caminho gratuito atual é Antigravity CLI
  e modelos `:free` do OpenRouter; Ollama/LM Studio rodam local sem limite).

## Em andamento

- Nada ainda. Projeto na fase de decisão: usar como está, adaptar ou reconstruir.

## Próxima tarefa

1. Fazer fork para a conta do usuário e subir com Docker Compose no PC dele.
2. Configurar IA gratuita (Antigravity CLI como principal, OpenRouter `:free` como fallback).
3. Testar o fluxo real com currículo fictício: buscar, pontuar, adaptar, exportar.

## Problemas conhecidos

- Limites gratuitos mudam sem aviso; conferir no painel de cada provedor.
- Scraping de LinkedIn/boards pode violar termos dos sites; ler `LEGAL_DISCLAIMER.md`.
- Ainda não foi testado localmente: nada foi executado, só lido o código.

## Como testar

- Subir: `cp .env.example .env` e `docker compose up --build -d` (dashboard em http://localhost)
- Backend: `docker compose exec -T backend sh -c "cd /app && python -m pytest backend/tests -q -p no:cacheprovider -m 'not live'"`
- Frontend: `bash tests/tools/fe-test.sh`
