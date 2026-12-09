---
description: Para qualquer um (é o que o B usa no notebook 2). Lê o estado do dia e diz em 5 linhas onde estamos e o próximo passo. Não executa nada.
---

# /status: onde estamos

**Só lê.** Nada de pull, commit, push, instalação ou edição. O único comando que muda algo é o `git fetch origin`, que
só atualiza a cópia local do remoto.

1. **Ache o estado:**
   - **No notebook 2, dentro do repositório do projeto:** `git fetch origin` e depois
     `git show origin/main:docs/ESTADO.md` (e `git show origin/main:docs/DECISOES.md`, para as últimas decisões).
   - **No modo Teto** (a pasta é o `teto`): o estado fica na branch do A. Ache a branch com
     `git branch -r --list "origin/feat/*-final-*"` (a do A, não a `*-final-interface` do B) e leia com `git show <essa-branch>:docs/final/ESTADO.md`.
   - **No notebook 1:** leia `docs/final/ESTADO.md`, `docs/ESTADO.md` ou `notas/ESTADO.md` (o que existir).
   - **Nenhum encontrado:** o projeto ainda não existe e o estado está só no notebook 1 (`notas/`, fora do git).
     Diga isso e "pergunte ao A em que fase ele está".
2. **A hora do dia:** `(Get-Date).AddMinutes(-N).ToString('HH:mm')` (Git Bash: `date -d "-N min" +%H:%M`), com N = a
   diferença do relógio em minutos que está no estado (0 no modo real). Escreva essa hora, nunca a do relógio.
3. **Responda em 5 linhas, nada mais:**
   1. `HH:MM | fase`
   2. Onde estamos (o que já está pronto: repositório, deploy, fluxo).
   3. O que **você** faz agora (a sua linha em "Tarefas"; no notebook 2, a do B).
   4. O que está atrasado em relação aos tetos (base no ar às 10h30, fluxo ponta a ponta às 12h30, congelamento às
      13h30), ou "nada atrasado".
   5. Próximo passo do time (o que o `/iniciar` do A vai fazer).

Se o estado parecer velho (a última decisão tem mais de 40 minutos), diga isso na linha 4: o A pode ter esquecido de
commitar.
