# Regras para qualquer IA neste projeto

Este repositório é um fork/adaptação do JobNavigator (MIT) para uso no Brasil.

## Antes de programar

1. Leia `docs/ESTADO-DO-PROJETO.md`, `docs/TAREFAS.md` e `docs/DECISOES.md`.
2. Leia `CONTRIBUTING.md` e siga as regras dele (contas/multi-tenancy, frontend, testes, CHANGELOG).
3. Confira `git status` e o último commit. Não desfaça trabalho de outra IA sem o usuário pedir.

## Durante a tarefa

- Faça somente a tarefa indicada pelo usuário. Uma tarefa por sessão.
- Não mude arquitetura, provedor de IA ou fonte de vagas sem registrar em `docs/DECISOES.md` e ter aprovação do usuário.
- Currículo só com experiência real do usuário. Nunca invente qualificação, cargo, curso ou resultado.
- Candidatura é manual: o sistema prepara, o usuário revisa e envia. Não automatize envio.
- Não coloque chave, senha ou token no código, em log ou em commit. Use `.env`/Settings.
- Em testes, use dados fictícios.
- Economize limite de IA: busca, filtro, dedup e pontuação inicial são código comum; IA só nas vagas selecionadas, com cache do resultado.

## Antes de terminar

1. Rode os testes da área alterada (comandos em `CONTRIBUTING.md`) e diga o resultado real: o que passou, o que falhou, o que não foi testado.
2. Atualize `docs/ESTADO-DO-PROJETO.md` (pronto, em andamento, próxima tarefa, problemas conhecidos).
3. Atualize `docs/TAREFAS.md` (mova a tarefa concluída e deixe a próxima clara).
4. Atualize `CHANGELOG.md` em `[Unreleased]` se o usuário perceber a mudança.
5. Faça um commit pequeno, com mensagem descritiva de um assunto só.
6. Responda ao usuário com: o que mudou, como testou e qual é a próxima tarefa.
