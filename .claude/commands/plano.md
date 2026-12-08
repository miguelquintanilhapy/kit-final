---
description: Às ~10h15, no projeto do dia. Quebra a ideia em tarefas por papel, com worktrees, ordem de merge, fluxo mínimo e gatilhos de plano B.
---

# /plano: quem faz o quê até as 13h30

Rode **dentro do projeto do dia**, depois do `/montar`. Leia `docs/DECISAO.md` (a ideia escolhida, a manchete, o
roteiro da demo de 30 s, o momento de impacto, os riscos e o que cortar), o `CLAUDE.md` (papéis e horários) e o
`docs/MONTAGEM.md` do kit (`../kit-final/docs/MONTAGEM.md`, parte B).

Escreva o plano em `docs/PLANO.md` e mostre-o. **Uma página.** Quem lê é o time com pressa.

## 1. Fluxo principal mínimo e o que é extra

- **Fluxo principal mínimo:** a sequência de passos que a demo de 30 s percorre, do estado inicial (dados
  fictícios carregados) até o momento de impacto. Cada passo: o que o usuário faz, o que o código decide, o que muda
  na tela. É **isso** que precisa funcionar de ponta a ponta no link público, e nada mais, até as 12h30.
- **Regra de negócio do núcleo:** liste as funções puras de `src/core` que o fluxo exige, cada uma com 2 ou 3 casos
  de teste (incluindo a borda: zero, limite exato, acima do limite).
- **Extras** (só depois de o fluxo fechar ponta a ponta): em ordem de valor para a demo. Marque cada um com o
  horário-limite para começar; passou do horário, não começa.

## 2. Tarefas por papel

Uma tabela por papel (1. código e deploy; 2. interface e demo; 3. pitch e triagem), com: tarefa, pasta(s) que ela
toca, critério de pronto, horário-alvo. Tarefas de 20 a 40 min; nenhuma maior que 1 h.

**Pastas separadas para não haver conflito:**

| Papel | Pode mexer em | Não mexe em |
|---|---|---|
| 1. Código e deploy | `src/core`, `src/server`, `src/app/api`, `package.json`, `next.config.ts`, `.github/` | `src/components`, `globals.css` |
| 2. Interface e demo | `src/components`, `src/lib`, telas em `src/app/**/page.tsx`, `src/app/globals.css`, `src/server/demo/` (dados fictícios), `public/` | `src/core`, `package.json` |
| 3. Pitch e triagem | `README.md`, `docs/PITCH.md`, `docs/VIDEO.md`, `public/prints/` | código |

Se uma tarefa precisa cruzar a fronteira (ex.: a tela precisa de um dado novo do núcleo), o papel 2 **pede** ao
papel 1 a função e usa um valor fictício até ela chegar. O contrato entre os dois (tipos de entrada e saída) é
combinado primeiro e fica em `src/core/types.ts`.

Tarefas que todo plano tem (adapte os nomes):

- **Papel 1:** núcleo com testes → caso de uso no servidor → (se usa IA) etapas 8 e 9 da MONTAGEM com o subagente
  `dados-ia` → fluxo ponta a ponta no link público → variáveis na Vercel → congelar às 13h30.
- **Papel 2:** tela do momento de impacto primeiro (com dados fictícios) → demais telas do fluxo → estados de
  carregando, vazio e erro → dados fictícios realistas (etapa 11) → conferência em 375/1440, claro/escuro. Use o
  subagente `interface`.
- **Papel 3:** pesquisa dos jurados (se não ficou pronta no `/desafio`) → conversar com um mentor até 11h30 sobre a
  manchete e a demo → rascunho do README de triagem → rascunho do pitch → prints e GIF assim que a tela de impacto
  existir → vídeo de reserva às 13h30 → ensaios.

## 3. Um worktree por pessoa e a ordem de merge

Se o time usa **um notebook só**, cada pessoa trabalha numa pasta própria (worktree), com o próprio nome nos
commits. Gere os comandos com os nomes do `CLAUDE.md`:

```bash
git config extensions.worktreeConfig true
git worktree add ../<nome>-p2 -b feat/<pessoa2>-interface
git worktree add ../<nome>-p3 -b docs/<pessoa3>-triagem
# em cada pasta (inclusive a principal, do papel 1):
git config --worktree user.name "<nome da pessoa>"
git config --worktree user.email "<e-mail da conta do GitHub dela>"
npm ci   # cada worktree tem o seu node_modules
npm run dev -- -p 3001   # papel 2 na porta 3001, papel 3 na 3002, se precisarem
```

O papel 1 fica na pasta principal, na `main` (ou numa `feat/<pessoa1>-fluxo`, se preferir). Cada pessoa abre o
Claude Code **na própria pasta**. Se alguém tem o próprio notebook, clona o repositório e usa a mesma branch.

**Ordem de merge** (quem junta é o papel 1, na pasta principal; `npm run check` verde antes de cada push):

1. Núcleo e contrato (`src/core/types.ts`), o quanto antes: os outros fazem `git merge main` na própria branch.
2. Tela do momento de impacto (papel 2) assim que mostrar dados fictícios.
3. Fluxo ponta a ponta (papel 1).
4. Demais telas e estados (papel 2).
5. README e prints (papel 3): só arquivos de documentação, sem conflito.

Merge com `git merge --no-ff feat/...`; em conflito, quem resolve é o dono da pasta. **Nunca `push --force`.**
Faça push da `main` a cada merge: a Vercel publica sozinha e o link público é sempre o estado real.

## 4. Gatilhos de plano B (por horário)

Monte a tabela com os gatilhos abaixo, adaptados à ideia (o "o que cortar" vem do `docs/DECISAO.md`):

| Horário | Se... | Então... |
|---|---|---|
| 10h30 | a base não está no ar na Vercel | papel 1 continua no deploy, papel 2 constrói a tela de impacto localmente; nada de funcionalidade nova até o link abrir |
| 11h00 | a regra do núcleo ainda não tem testes passando | simplificar a regra para o caso da demo (um cenário certo vale mais que três aproximados) |
| 11h30 | nenhum modelo de IA respondeu no `check:ai` | seguir com a chave paga de reserva; se nem ela, modo demo com resposta gravada e a IA vira "próximo passo" no pitch |
| **12h00** | **Checagem do plano B (obrigatória):** a IA não está lendo de verdade no link público | **modo demo com resposta gravada** na demo; continuar tentando a IA só até 12h30 |
| 12h30 | o fluxo não fecha ponta a ponta no link público | **cortar** [o primeiro item de "o que cortar"] e ligar os passos que funcionam com dados fictícios |
| 13h00 | ainda há extra em andamento | parar extras; só polimento da tela de impacto, `/triagem` e `/checar-demo` |
| **13h30** | (sempre) | **código congelado.** Só correção de algo quebrado na demo, com aprovação do papel 1. Gravar o vídeo de reserva |

Às 12h00, rode a checagem: abra o link público numa janela anônima, percorra o fluxo da demo e responda à tabela.
Diga ao time, em uma linha por gatilho, o que vale.

## 5. Fechar e PARAR

Mostre o `docs/PLANO.md` e pergunte: **"O plano está bom? Alguém quer trocar tarefa ou horário?"** Espere a
resposta antes de começar qualquer tarefa. Depois, commite o plano (`docs: plano do dia`) com o nome de quem estiver
no notebook.
