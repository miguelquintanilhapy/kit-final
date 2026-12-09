---
description: Às ~10h15, no projeto do dia (ou no ../teto, no modo Teto), no notebook 1. Quebra a ideia em tarefas para A (notebook 1), B (notebook 2) e C (celular), com branches, ordem de merge, fluxo mínimo e gatilhos de plano B.
---

# /plano: quem faz o quê até as 13h30

Rode **uma vez só, no notebook 1 (A), dentro do projeto do dia**, depois do `/montar`. Assim existe uma versão só do
plano: o notebook 2 (B) lê o `docs/PLANO.md` depois de clonar o repositório. Leia `docs/DECISAO.md` (a ideia
escolhida, a manchete, o roteiro da demo de 30 s, o momento de impacto, os riscos e o que cortar), o `CLAUDE.md`
(papéis, horários e o ambiente do dia) e o `docs/MONTAGEM.md` do kit (`..\kit-final\docs\MONTAGEM.md`, parte B).

Escreva o plano em `docs/PLANO.md` e mostre-o. **Uma página.** Quem lê é o time com pressa. Os dois notebooks são
Windows: todo comando do plano é **PowerShell 7**.

## 1. Fluxo principal mínimo e o que é extra

- **Fluxo principal mínimo:** a sequência de passos que a demo de 30 s percorre, do estado inicial (dados
  fictícios carregados) até o momento de impacto. Cada passo: o que o usuário faz, o que o código decide, o que muda
  na tela. É **isso** que precisa funcionar de ponta a ponta no link público, e nada mais, até as 12h30.
- **Regra de negócio do núcleo:** liste as funções puras de `src/core` que o fluxo exige, cada uma com 2 ou 3 casos
  de teste (incluindo a borda: zero, limite exato, acima do limite). A primeira peneira olha o que foi construído:
  núcleo testado é execução técnica visível.
- **Extras** (só depois de o fluxo fechar ponta a ponta): em ordem de valor para a demo. Marque cada um com o
  horário-limite para começar; passou do horário, não começa.

## 2. Tarefas de A, B e C

Uma tabela por pessoa, com: tarefa, pasta(s) ou lugar, critério de pronto, horário-alvo. Tarefas de 20 a 40 min;
nenhuma maior que 1 h. Use os nomes que o time preencheu no `CLAUDE.md`; se ainda estiverem como _(nome)_,
pergunte quem é A, B e C antes de escrever o plano.

**Pastas separadas para não haver conflito entre os dois notebooks:**

| Quem | Pode mexer em | Não mexe em |
|---|---|---|
| **A** (notebook 1) | `src/core`, `src/server` (menos `src/server/demo/dados.ts`), `src/app/api`, `scripts/`, `package.json` e `package-lock.json`, `next.config.ts`, `.github/`, `README.md`, `docs/` (menos `docs/PITCH.md`) | `src/components`, `globals.css` |
| **B** (notebook 2) | `src/components`, `src/lib`, telas em `src/app/**/page.tsx`, `src/app/globals.css`, `src/server/demo/dados.ts` (dados fictícios), `public/` | `src/core`, `package.json`, `README.md` |
| **C** (celular) | `docs/PITCH.md` (commit no notebook 1, ver abaixo) | código |

- Se uma tarefa precisa cruzar a fronteira (ex.: a tela precisa de um dado novo do núcleo), o B **pede** ao A a
  função e usa um valor fictício até ela chegar. O contrato entre os dois (tipos de entrada e saída) é combinado
  primeiro e fica em `src/core/types.ts`.
- **Só o A instala pacote** (o `package-lock.json` é o arquivo que mais dá conflito). O B pede ("preciso de uma
  biblioteca de ícones"); o A instala, commita e avisa; o B traz com `git merge origin/main`.

Tarefas que todo plano tem (adapte os nomes):

- **A:** núcleo com testes → caso de uso no servidor → (se usa IA) etapas 8 e 9 da MONTAGEM com o subagente
  `dados-ia` (Gemini primeiro) → fluxo ponta a ponta no link público → variáveis na Vercel → merges do B → `/triagem`
  às ~13h, com o README do projeto (topo de triagem e "Execução técnica") → congelar às 13h30 → `/pitch` com o C.
- **B:** tela do momento de impacto primeiro (com dados fictícios) → demais telas do fluxo → estados de carregando,
  vazio e erro → dados fictícios realistas (etapa 11, com o `dados-ia`) → conferência em 375/1440, claro/escuro →
  `/checar-demo` às ~13h. Use o subagente `interface`. O B trabalha em **modo demo** (sem `.env.local`): a IA de
  verdade é testada pelo A e no link público; chave não passa de um notebook para o outro.
- **C:** a lista da seção 3, inteira no celular.

## 3. A lista do C (sem computador)

O C não tem notebook: **nenhuma tarefa dele pode depender de computador**. Gere a lista com horário, o que fazer e
onde (celular, conversa, papel), adaptada à ideia. A base:

| Horário | Tarefa | Onde |
|---|---|---|
| 10h | Pesquisar jurados e patrocinador (o que valorizam, a pergunta provável de cada um); mandar ao A e ao B as 3 linhas mais úteis | Navegador do celular |
| 10h–10h30 | Rascunho do pitch: a dor (a pessoa concreta), a manchete e o fechamento, a partir do `docs/DECISAO.md` e do modelo `roteiro-pitch.md` do kit | Notas do celular ou Google Docs |
| 10h30 | Perguntar à organização o que ainda falta: formato da entrega, slides, uma ou duas pessoas no palco, tempo de perguntas | Conversa |
| até 11h30 | Conversar com um mentor sobre a manchete e a demo de 30 s; trazer a resposta em uma frase para o A e o B | Conversa |
| assim que o link abrir | **Testar o app no celular**: abre? entende em 30 s? o botão principal é óbvio? Mandar print e o que confundiu ao B | Celular, no 4G (rede de fora, como o júri) |
| 12h | Checagem do plano B: percorrer a demo no link público, no celular, e dizer ao A o que quebrou | Celular |
| 12h–13h | Respostas curtas para o júri (modelo de negócio, concorrentes, "e se a IA errar?", privacidade, "por que não uma planilha?") | Notas do celular |
| 13h | Slides, se permitidos: no máximo 6, no Google Slides do celular; baixar o PDF | Celular |
| 13h30 | **Gravar o vídeo de reserva** pelo roteiro do `docs/VIDEO.md` (o `/triagem` escreve): gravação de tela do celular no link público, ou, se a demo for melhor no computador, a gravação da tela do notebook 1 (`Win+Alt+R`) com o C narrando. Duas tomadas; salvar no celular **e** num link | Celular |
| 13h30 | `/pitch` junto com o A no notebook 1: o rascunho do C vira o `docs/PITCH.md` | Ao lado do A |
| 14h–15h | Dois ensaios cronometrados (o C apresenta) | Fora do computador |

**Commits do C:** o histórico precisa mostrar o trabalho dos três. O C usa o **notebook 1 por 2 minutos**: põe o
texto em `docs/PITCH.md` e commita com a própria identidade **só naquele commit** (o `git config` do notebook continua
o do A):

```powershell
git add docs/PITCH.md
git -c user.name="<nome do C>" -c user.email="<e-mail noreply do GitHub do C>" commit -m "docs: rascunho do pitch" -- docs/PITCH.md
```

O `-- docs/PITCH.md` faz o commit levar só o arquivo do C, mesmo que o A tenha outra coisa em `git add`. O A envia
esse commit no próximo push dele, **com um commit do A por cima** (com o repositório privado, a Vercel Hobby pode
bloquear o deploy quando o último commit enviado é de outra pessoa). Pelo menos um commit do C: o rascunho do pitch até as 12h. Assim o commit
nasce na história do A e não diverge do remoto (no teste de uso, um commit pelo site enquanto o A tinha commit local
fez o `git pull --ff-only` falhar).

**Alternativa**, só se o notebook 1 não puder parar: pelo **site do GitHub no celular** (abrir o repositório →
`docs/PITCH.md` → editar → "Commit changes" com a conta dele), com mensagem `docs: ...`; avise o A, que faz
`git pull` antes do próximo push.

## 4. Branches e a ordem de merge

Cada notebook tem a sua cópia do repositório, e cada pessoa commita com o próprio nome. **O A trabalha na `main`** e
é o único que junta. **O B trabalha numa branch própria**, a mesma o dia todo.

No notebook 2 (B), uma vez, na pasta que contém o `kit-final` (gere os comandos com o endereço real do repositório):

```powershell
git clone https://github.com/<conta>/<nome>.git
Set-Location <nome>
git config user.name "Nome do B"
git config user.email "<id>+<usuario-do-b>@users.noreply.github.com"
git switch -c feat/<b>-interface
npm ci
```

- O `npm ci` no Windows leva alguns minutos (antivírus). O B abre o Claude Code **na pasta do projeto** (ele lê o
  `CLAUDE.md` e os subagentes copiados pelo `/montar`); o `..\kit-final` e o `..\teto` estão ao lado, como no
  notebook 1.
- Confira antes do primeiro commit: `git config user.name` mostra o B.

O ciclo do B (a cada pedaço que funciona, ~30 min):

```powershell
git add -A
git commit -m "feat: tela do momento de impacto com dados fictícios"
git push -u origin feat/<b>-interface
```

E para trazer o que o A juntou (núcleo novo, pacote novo): `git fetch origin` e depois `git merge origin/main`.

O ciclo do A, quando o B avisa que mandou um pedaço (`npm run check` verde antes de cada push):

```powershell
git pull
git fetch origin
git merge --no-ff origin/feat/<b>-interface
npm run check && git push origin main
```

**Ordem de merge:**

1. Núcleo e contrato (`src/core/types.ts`), o quanto antes: o B faz `git merge origin/main` em seguida.
2. Tela do momento de impacto (B) assim que mostrar dados fictícios.
3. Fluxo ponta a ponta (A).
4. Demais telas e estados (B).
5. README (A) e `docs/PITCH.md` (C): documentação, sem conflito.

Em conflito, quem resolve é o dono da pasta (se o conflito é numa pasta do B, o A não resolve: pede ao B para fazer
`git merge origin/main` na branch dele e mandar de novo). **Nunca `push --force`.** Push da `main` a cada merge: a
Vercel publica sozinha e o link público é sempre o estado real.

**Rede de segurança (a Vercel Hobby só volta para o deploy anterior):** cada vez que o fluxo da demo funcionar no
link público, o A cria uma tag com a hora:

```powershell
git tag demo-ok-1140
git push origin demo-ok-1140
```

Se a `main` quebrar o link público: `git revert <commit-ruim>` e push (nunca reescrever histórico). O último estado
bom está sempre numa tag, e o Instant Rollback da Vercel cobre só o deploy imediatamente anterior.

## 5. Gatilhos de plano B (por horário)

Monte a tabela com os gatilhos abaixo, adaptados à ideia (o "o que cortar" vem do `docs/DECISAO.md`):

| Horário | Se... | Então... |
|---|---|---|
| 10h30 | a base não está no ar na Vercel | o A continua no deploy, o B constrói a tela de impacto localmente; nada de funcionalidade nova até o link abrir |
| 10h45 | o notebook 2 não clonou ou não rodou o `npm ci` | o B começa a tela no notebook 2 só com o que já baixou, ou senta ao lado do A e trabalha no notebook 1 numa branch própria, com o próprio `git config user.name` naquele commit |
| 11h00 | a regra do núcleo ainda não tem testes passando | simplificar a regra para o caso da demo (um cenário certo e testado vale mais que três aproximados) |
| 11h30 | nenhum modelo de IA respondeu no `check:ai` (cota gratuita no fim, 503 do Gemini) | seguir com a chave paga de reserva, se houver; senão, modo demo com resposta gravada e a IA vira "próximo passo" no pitch |
| **12h00** | **Checagem do plano B (obrigatória):** a IA não está lendo de verdade no link público | **modo demo com resposta gravada** na demo; continuar tentando a IA só até 12h30 |
| 12h30 | o fluxo não fecha ponta a ponta no link público | **cortar** [o primeiro item de "o que cortar"] e ligar os passos que funcionam com dados fictícios |
| 13h00 | ainda há extra em andamento | parar extras; só a execução visível (`/triagem` no notebook 1), o polimento da tela de impacto e o `/checar-demo` (notebook 2) |
| **13h30** | (sempre) | **código congelado.** Último merge do B; depois, só correção de algo quebrado na demo, com aprovação do A. Tag final `demo-ok-final`. O C grava o vídeo de reserva |

Às 12h00, rode a checagem: o A abre o link público numa janela anônima, o C abre no celular, e os dois percorrem o
fluxo da demo. Diga ao time, em uma linha por gatilho, o que vale.

## Tipo especificação (o enunciado já dizia o que construir)

Vale se a segunda linha do `docs/DECISAO.md` diz `Tipo: especificação`. Combina com o modo Teto. Tudo acima vale,
com estas mudanças:

- **A seção 1 vira a tabela de requisitos.** Crie `docs/REQUISITOS.md` (no modo Teto, `docs/final/REQUISITOS.md`)
  a partir da tabela do `docs/DECISAO.md`, com uma coluna a mais, **Status** (`a fazer`, `teste vermelho`,
  `verde`, `parcial`), e a coluna **Teste** com o arquivo e o nome (`src/core/pedido.test.ts`, "R3: ..."). É o
  quadro do dia: quem fecha um requisito atualiza a linha.
- **Ordem das tarefas: teste antes do código, requisito por requisito.** Para cada requisito obrigatório, a tarefa
  é "escrever o teste `R<n>: ...` (vermelho) → código até ficar verde → status `verde`". Os obrigatórios vêm antes
  dos desejáveis, e os dois antes do diferencial.
- **Se houver testes automáticos oficiais** (ou exemplos de entrada e saída), eles entram no repositório e na CI na
  primeira hora, e o placar ("12 de 20 passando") é anotado a cada merge.
- **O diferencial** escolhido pelo time vira um extra com horário-limite: só começa com **todos os obrigatórios
  verdes**, e nunca depois das 12h30. Se ele tocar o caminho de um requisito, o teste desse requisito tem que estar
  verde antes e depois do merge.
- **Ambiguidades:** o C traz as respostas dos organizadores; cada resposta que muda a leitura vira uma linha
  atualizada em `docs/REQUISITOS.md` (e o teste correspondente muda **antes** do código). As que ninguém respondeu
  até 10h30 seguem a suposição provisória, escrita no README.
- **Gatilhos, a mais:** às 11h30, algum obrigatório sem teste escrito → parar o que for desejável e escrever os
  testes que faltam; às 12h30, algum obrigatório vermelho → todo mundo nele, e o diferencial sai do plano.

## Modo Teto (a final pediu para evoluir o Teto)

Vale se o `/montar` preparou a branch do dia no `..\teto` (existe `docs\final\DECISAO.md` lá). Rode o `/plano`
**dentro do `..\teto`** (no ensaio, dentro da cópia que o `/montar` criou), no notebook 1. Tudo acima vale, com
estas mudanças:

**Ensaio ou dia da final?** Antes de qualquer `git push`, `gh pr` ou tag enviada, rode `git remote -v`. Se não
mostrar nada, esta pasta é a **cópia de ensaio** do `/montar` (parte T, "Modo ensaio"): faça tudo localmente e, no
lugar de push, pull request e merge, só escreva os comandos que rodariam no dia. Se mostrar o `origin` do Teto e
hoje não for 12/12/2026, ou se o `docs\final\DECISAO.md` não tiver a linha `Liberação do Teto: sim`, **pare**: o
repositório real só é usado no dia da final, depois da liberação confirmada.

- **A regra principal é o `AGENTS.md` do Teto** (check verde, eval na CI, `PROMPT_VERSION`, migração nova só com o
  dono do banco, pull request para a `main` com merge sem squash, nada de push direto na `main`). Os papéis e os
  horários vêm do `..\kit-final\CLAUDE.md`.
- **Arquivos do dia em `docs\final\`**: o plano vai em `docs\final\PLANO.md` (o `docs\PLANO.md` do Teto é o plano da
  fase 1: não sobrescreva), o pitch em `docs\final\PITCH.md`.
- **Seção 1, a mais:** "**O que não pode quebrar**": os fluxos do Teto que a funcionalidade toca (ex.: nota →
  conferir → painel, o simulador, os alertas) e os testes que já os protegem. A cada merge: `npm run check`, o eval
  em replay e o fluxo antigo percorrido na prévia da Vercel.
- **Pastas** (a estrutura é a do Teto): o **A** mexe em `src/core`, `src/server`, `src/app/api`, `scripts/`,
  `fixtures/`, `supabase/migrations/` (só com o dono do banco), `package.json`, `README.md` e `docs/` (menos
  `docs/final/PITCH.md`); o **B** em `src/components`, `src/lib`, nas telas de `src/app/` e no `globals.css` (tokens
  de cor com papel, `../teto/docs/INTERFACE.md`); o **C** só em `docs/final/PITCH.md`.
- **Dados fictícios e cota são da produção:** o `.env.local` dos dois notebooks aponta para o Supabase do Teto, o
  mesmo da produção. Tudo o que o A ou o B confirmam localmente aparece na demo pública, e a cota de leituras de IA
  (no banco) é do time inteiro. Teste com dados fictícios, reenvie notas já enviadas (o cache por hash não gasta
  IA) e combine quem roda `npm run seed:demo` (só o A, com o time de acordo, porque mexe na produção).
- **Branches:** a branch do A (`feat/<a>-final-<assunto>`, com o pull request em rascunho para a `main`) é a de
  integração. No notebook 2, o B parte dela (no ensaio, a cópia sem remoto, o B **não** roda este bloco: ele mexeria
  no `..\teto` real):

  ```powershell
  Set-Location ..\teto
  git switch main
  git pull
  git status
  git fetch origin
  git switch -c feat/<b>-final-interface origin/feat/<a>-final-<assunto>
  Copy-Item ..\kit-final\.claude -Destination . -Recurse
  Add-Content .git\info\exclude '.claude/'
  npm ci
  ```

  O A junta a branch do B na dele (`git fetch origin`, `git merge --no-ff origin/feat/<b>-final-interface`, check e
  eval verdes, `git push`); a CI roda no pull request.
- **Para a produção (o link do júri), só por pull request:** no máximo dois merges na `main`, um quando o fluxo
  fechar ponta a ponta na prévia (até 12h30) e o último antes das 13h30. Em cada um:

  ```powershell
  gh pr ready <numero>
  gh pr checks <numero> --watch
  gh pr merge <numero> --merge
  ```

  Depois do primeiro merge, a branch continua: abra outro pull request dela para a `main`
  (`gh pr create --base main --fill`). Tag em cada estado bom da `main` (`git tag demo-ok-1230` no commit de merge).
- **Se a produção quebrar depois de um merge:** Instant Rollback na Vercel (volta ao deploy anterior, que é o de
  antes do merge) e, em seguida, um pull request de `git revert`. Nunca push direto na `main`.
- **Lista do C, a mais:** às 10h, **antes de qualquer merge**, os prints do "antes" no celular (a produção ainda é o
  Teto da fase 1: as telas que vão mudar). O C commita o pitch no notebook 1, **na branch do A**, do mesmo jeito
  (`docs/final/PITCH.md`, com `git -c user.name=... -c user.email=...`), nunca na `main`. Alternativa: pelo site do
  GitHub, com o seletor de branch na branch do A; aí o A faz `git pull` antes do próximo push.
- **Gatilhos, a mais:**

  | Horário | Se... | Então... |
  |---|---|---|
  | 11h00 | a funcionalidade precisa de migração e o dono do banco não aplicou | fazer a versão sem banco (no aparelho ou em tabela reservada) ou cortar |
  | 11h30 | a mudança quebrou um teste antigo ou o eval | reverter os commits que quebraram (`git revert`, sem reescrever histórico) e refazer menor; o que já funcionava vale mais que o novo |
  | 12h30 | nenhum merge na `main` ainda | mesclar o que funciona com a CI verde, ou cortar até caber |
  | **13h30** | (sempre) | último merge na `main` com a CI verde; depois, só correção crítica, por pull request |


## 6. Fechar e PARAR

Mostre o `docs/PLANO.md` e pergunte: **"O plano está bom? Alguém quer trocar tarefa ou horário?"** Espere a
resposta antes de começar qualquer tarefa. Depois, o A commita o plano (`docs: plano do dia`; no modo Teto, em
`docs/final/PLANO.md`, na branch do dia) e faz push, para o B
clonar o repositório já com ele; mande ao C (pelo celular) o link do `docs/PLANO.md` no GitHub.
