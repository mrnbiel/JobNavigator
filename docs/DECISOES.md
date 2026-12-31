# Decisões

Registrar aqui toda decisão que outra IA não deve desfazer sem aprovação do usuário.

- Base: JobNavigator (MIT), adaptando — não reconstruir do zero sem motivo forte.
- Custo de IA: zero. Principal Antigravity CLI (gratuito), fallback OpenRouter `:free`.
  Ollama local é opção se o PC aguentar. Nada de API paga sem o usuário aprovar.
- Economia de limite: IA só nas vagas selecionadas (pontuação leve primeiro,
  completa só nas melhores), com cache; busca/filtro/dedup sem IA.
- Currículo só com experiência real; lacunas são apontadas, nunca preenchidas com invenção.
- Candidatura sempre manual: o sistema prepara, o usuário revisa e envia.
- Uma IA por vez no código, uma tarefa por sessão, commit ao final de cada tarefa.
- Segredos fora do Git: chaves só em `.env`/Settings, nunca no chat nem em commit.
- Dados de teste fictícios; dados reais só no uso pessoal do usuário.
