# Git: fluxo de trabalho

Um fluxo simples mantém a `main` sempre utilizável.

- Crie uma branch curta por tarefa: `git switch -c nota-exemplo`.
- Commits pequenos e com mensagem no imperativo: "Adiciona nota de Git".
- `git status` e `git diff` antes de commitar evitam arquivos esquecidos.
- Atualize a branch com a `main` antes de abrir o pull request.
- No PR, descreva o que muda e como conferir; peça revisão quando houver dúvida.
- Resolva conflitos localmente, teste de novo e só então faça merge.
- Apague a branch depois do merge para manter o repositório limpo.
- Nunca force push em branch compartilhada sem avisar o time.

Regra prática: se o PR ficou grande demais para revisar, divida em PRs menores.
