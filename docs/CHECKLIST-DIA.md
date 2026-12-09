# Checklist da final

Equipe **Claude's Plan**: Miguel, Guilherme e Mateus. Imprima ou deixe aberto no celular. Marque com `x` à medida
que fizer. Comandos em **PowerShell 7** (os dois notebooks do dia são Windows).

**Quem é quem:** A _(nome)_, notebook 1 (código, deploy, merges, triagem); B _(nome)_, notebook 2 (interface, dados
fictícios, momento de impacto); C _(nome)_, só celular (pesquisa, mentores, pitch, vídeo de reserva; apresenta).

## Antes de sábado

- [ ] **Credenciamento dos três até 10/12 às 23h59** (cada integrante faz o seu).
  - [ ] Miguel
  - [ ] Guilherme
  - [ ] Mateus
- [ ] **Respostas da organização** (perguntas enviadas por e-mail; se o regulamento proibir algo, ele vence o kit).
  Anote aqui e na seção 11 do `docs/BRIEFING.md`:
  - [ ] Pode usar IA na final? _(a fase 1 incentivava; anotar a resposta)_
  - [ ] Pode levar material preparado (este kit: instruções e receita, sem código de app)?
  - [ ] O desafio é único para todos ou por trilha? (A nossa: Pagamentos & finanças.)
  - [ ] Formato da entrega: repositório (público ou privado?), link do app, vídeo (duração?), slides?
  - [ ] Critérios de avaliação. Se vierem, recalibrar os pesos (ver `CLAUDE.md`, "Onde ficam os pesos").
  - [ ] Pitch: pode usar slides? Podem ser dois apresentadores? Tem tempo de perguntas?
  - [ ] Pode usar código escrito antes do evento (bibliotecas, sim; o nosso Teto, provavelmente não)?
  - [ ] A final pede **projeto novo** ou **evoluir o projeto da fase 1**? O Teto é liberado para edição no dia, e
    a partir de que horário?
  - [ ] O enunciado pode ser uma **especificação fechada** (API a implementar, integração com a API do patrocinador,
    testes automáticos)? Se houver testes oficiais ou sandbox, quando recebemos e como rodamos? Há um canal para
    tirar dúvidas do enunciado na manhã do dia (o C leva as perguntas do `/desafio`)?
- [ ] Quem é A, B e C preenchido no `CLAUDE.md` e acima.
- [ ] Contas do GitHub dos três anotadas (o A convida o B e o C para o repositório do projeto no sábado).
- [ ] Simulado de quinta feito **com os dois notebooks e o celular do dia** (`docs/SIMULADO.md`) e o kit ajustado.

## Véspera (sexta)

**Nos dois notebooks** (o 1, do A: _(nome)_; o 2, do B: _(nome)_), marcando cada item duas vezes:

- [ ] Carregados, com os carregadores na mochila. **Filtro de linha** (extensão com várias tomadas) na mochila.
- [ ] Instalação do README (passos 1 a 11) conferida, no **PowerShell 7**:
  - [ ] `$PSVersionTable.PSVersion` começa com 7.
  - [ ] `node -v` (24+), `git --version`, `gh auth status` (com a conta do dono daquele notebook).
  - [ ] `git config --global user.name` e `user.email` mostram o dono daquele notebook (A no 1, B no 2). O e-mail é o
    **noreply** do GitHub da pessoa (github.com → Settings → Emails, `<id>+<usuario>@users.noreply.github.com`): o
    histórico pode ficar público, e o e-mail pessoal não aparece.
  - [ ] `Get-ExecutionPolicy -Scope CurrentUser` responde `RemoteSigned` (senão o `npx` não roda).
  - [ ] `git config --global core.longpaths` responde `true`.
  - [ ] Claude Code abrindo e logado (a conta de cada um); na pasta do kit, `/` lista `/desafio`, `/montar` etc.
- [ ] `kit-final` e `teto` clonados **lado a lado**, na pasta `hackbrasil`, e atualizados: `git pull` nos dois, sem
  pedir senha (a conta tem acesso aos dois repositórios).
- [ ] Teste do `create-next-app` numa pasta descartável (enche o cache do npm e acelera o dia), na pasta
  `hackbrasil`:
  - `npx create-next-app@latest teste-vespera --yes --disable-git`
  - depois `Remove-Item teste-vespera -Recurse -Force`
- [ ] Chromium do Playwright instalado (para o `/checar-demo`, obrigatório no notebook 2):
  `npx playwright install chromium`.
- [ ] GitHub logado no navegador dos dois.

Só no **notebook 1** (A):

- [ ] `npx vercel whoami` responde com a conta da Vercel do time.
- [ ] Logins no navegador: Vercel, Supabase, Google AI Studio, OpenRouter.
- [ ] Chaves de IA **válidas hoje** (Gemini e OpenRouter), guardadas no **gerenciador de senhas** de quem é dono de
  cada uma. Nunca em arquivo do repositório, chat ou print.
- [ ] Chave paga de reserva: decidida? Se sim, com **limite de gasto rígido** configurado e testado (ver
  `docs/MONTAGEM.md`, etapa 8).
- [ ] As chaves entram **só no notebook 1** (o B trabalha em modo demo). Nunca passam de um notebook para o outro
  por chat.

De novo **nos dois notebooks**:

- [ ] Verificação em duas etapas ativa nas contas (GitHub dos três; Vercel e Supabase do A), e os celulares do 2FA
  juntos no sábado.
- [ ] Notificações desligadas ("Não incomodar" / Assistente de Foco do Windows), abas e favoritos pessoais fora da
  janela da demo.
- [ ] Windows Update pausado até domingo (Configurações → Windows Update → Pausar), para não reiniciar no meio.
- [ ] **4G de reserva:** um celular com dados e roteador (hotspot) testado com os dois notebooks ao mesmo tempo.

**Celular do C** (_(nome)_):

- [ ] Carregador portátil cheio e cabo.
- [ ] O nome e o **e-mail noreply do GitHub do C** (Settings → Emails) anotados no notebook 1 (o commit dele sai lá, com
  `git -c user.name=... -c user.email=...`; ver `/plano`, "Commits do C").
- [ ] Alternativa: GitHub logado no navegador do celular, com a verificação em duas etapas; testado editar um arquivo
  e commitar pelo site (num repositório de teste).
- [ ] Google Docs e Google Slides instalados e logados.
- [ ] Caminho da foto do enunciado até o notebook 1 combinado e testado (ex.: e-mail para si mesmo ou Google Drive).
  No Claude Code, a foto entra arrastando o arquivo para o terminal.
- [ ] Gravação de tela testada, com o microfone, se o vídeo for narrado; espaço livre para o vídeo.
- [ ] Dados móveis ativos (para testar o app fora do Wi-Fi do evento).
- [ ] O modelo `docs/modelos/roteiro-pitch.md` do kit salvo no celular (abre sem internet).
- [ ] **Alarmes para sábado**, todos com o nome "rodem /iniciar": **10h30, 12h, 12h30, 13h e 13h30**. Quando tocar, o C
  avisa o A.

**Modo Teto** (prepare mesmo sem saber se vai ser usado; a final pode pedir para evoluir o Teto). **Não escreva
nenhum código no Teto antes da final:** nada de branch, commit, tag, push, nem comando que mude arquivo versionado.
Ao terminar, `git -C teto status` tem que dizer que não há nada a commitar. Ensaio do modo Teto (simulado incluso)
só numa **cópia** em pasta descartável, sem remoto (`docs/MONTAGEM.md`, parte T, "Modo ensaio"); no repositório real,
a parte T só roda em 12/12, depois de o time responder "sim" à pergunta da liberação. Nos **dois notebooks**, na pasta
`hackbrasil`:

- [ ] Dentro do `teto`: `npm ci` (e não `npm install`, que pode mudar o `package-lock.json`).
- [ ] `.env.local` criado a partir do modelo (`Copy-Item .env.example .env.local`) e preenchido pelo dono de cada
  chave, seguindo o README do Teto (passos 3 a 5): as chaves de IA de quem usa o notebook e as do Supabase do Teto,
  passadas pelo dono do banco por um canal seguro (gerenciador de senhas), **nunca por chat**. O `.env.local` é
  ignorado pelo git.
- [ ] `npm run dev` abre `http://localhost:3000` com o Painel e os dados da demo.
- [ ] `npm run check` verde (anote o número de testes) e
  `npm run eval -- --no-write --min-correct 0.75 --max-silent-wrong 0.10` verde.
- [ ] `npm run check:supabase` termina com `Tudo certo.` (só lê o banco).
- [ ] **Não rode** `npm run seed:demo` (mexe nos dados da produção), `npm run check:ai` nem `npm run eval:record`
  (gastam a cota de IA). Nem `npm run eval` sem `--no-write` (reescreve `docs/EVAL-RESULTS.md`).
- [ ] `git -C teto status` limpo depois de tudo.
- [ ] Permissão de push no Teto com a conta de cada notebook:
  `gh api repos/miguelquintanilhapy/teto --jq '.archived, .permissions.push'` responde `false` e `true`. (Só
  confere; não use essa permissão antes da final.)

Contas do Teto (uma vez, não por notebook):

- [ ] **Vercel:** o A vê o projeto do Teto (deploys, prévias de branch e o Instant Rollback). Se o projeto é de outra
  conta, o dono convida o A para o time da Vercel.
- [ ] **Supabase:** o A abre o painel do projeto do Teto (para ver dados e logs). Migração só o **dono do banco**
  aplica: quem é, _(nome)_, e ele estará no evento ou disponível pelo celular no sábado?
- [ ] O link de produção do Teto abre numa janela anônima, sem login, e a aba Mais mostra a versão da `main`.

Pessoas:

- [ ] Documento com foto e o que o credenciamento pedir.
- [ ] Horário de saída combinado para chegar **antes das 8h30** (as atividades começam às 8h).

## No dia (sábado, 12/12)

**Chegada**

- [ ] FMUSP, Av. Dr. Arnaldo, 455 (metrô **Clínicas**, linha 2-Verde). Atividades a partir das 8h; chegar **antes das
  8h30**.
- [ ] Comida e **água** para o dia (lanche que não suja o teclado); café da manhã antes.
- [ ] Achar a tomada mais próxima e testar a internet do local e o 4G.
- [ ] `git pull` no `kit-final` e no `teto`, **nos dois notebooks**.
- [ ] Ver o palco, se der: tamanho do telão, luz (tema claro ou escuro?), cabo (HDMI/USB-C) e adaptador para o
  notebook.

**Horários e quem faz o quê**

| Horário | O quê | Quem |
|---|---|---|
| 9h20 | **`/iniciar`** no `kit-final`, notebook 1: abertura, lista do C, `/desafio` (o C fotografa o enunciado e manda; o A cola na conversa). A cada fase, `/iniciar` de novo; travou, conversa nova e `/iniciar` | Todos |
| ~9h50 | Escolher a ideia (critério de desempate pronto) | Todos |
| 10h | `/montar`, depois `/plano` no projeto, **só no notebook 1**. O C começa a pesquisa e o rascunho do pitch | A no notebook 1; todos revisam o plano |
| ~10h20 | O A convida o B e o C (etapa 6); o B aceita, clona o projeto no notebook 2, cria a branch e roda `npm ci` | B |
| 10h30–12h | Fluxo principal com testes (A, `main`); tela do momento de impacto (B, branch própria); pitch, mentor e teste no celular (C) | Cada um na sua lista |
| **12h** | **Checagem do plano B** (gatilhos do `docs\PLANO.md`): o A no notebook, o C no celular | A conduz |
| 12h30 | Fluxo ponta a ponta no link público, ou corte | A decide |
| ~13h | `/triagem` no notebook 1 (execução técnica visível, README) e `/checar-demo` no notebook 2 | A e B |
| **13h30** | **Código congelado.** Último merge do B. Tag `demo-ok-final`. Gravar o vídeo de reserva. `/pitch` no notebook 1 | C grava; A e C no roteiro |
| 14h | Fim da competição. Conferir a entrega (link, repositório, vídeo) | A confere; C confere o vídeo |
| 14h–15h | **Dois ensaios cronometrados** (sem mexer no código) | C apresenta; A e B cronometram |
| 14h40 | Anúncio do Top 10 | |
| 15h–16h30 | Pitch (se convidados): app recomeçado, zoom 125–150%, vídeo de reserva aberto numa aba | C apresenta; quem clica a demo é o A ou o B, se forem duas pessoas |
| 17h30 | Premiação | |

**Antes de entregar (até 14h)**

- [ ] Link público abre numa janela anônima, sem login, no momento de impacto.
- [ ] `npm run check` verde e CI verde no último commit da `main`.
- [ ] README com a manchete na 1ª linha, link, selo da CI, print/GIF, "teste em 30 segundos" e "Execução técnica".
- [ ] Vídeo de reserva gravado, salvo no notebook e num link.
- [ ] `git status` limpo, último commit na `main`, nenhuma chave no repositório.
- [ ] Commits dos três integrantes no histórico, cada um com o próprio nome (`git shortlog -sne`): o A e o B pelos
  notebooks, o C no notebook 1 com a identidade dele (ou pelo site do GitHub).
- [ ] A branch do B juntada na `main` (nada do B ficou só na branch).
- [ ] Repositório com a visibilidade que a entrega pede.
- [ ] Entrega enviada no formato do regulamento, **com confirmação** (print da tela de envio).
- [ ] **Modo Teto:** o pull request da final mesclado na `main` com a CI verde (sem squash); a produção mostra a
  versão nova na aba Mais; o README do Teto tem a seção "Na final do Hack Brasil" com o antes e o depois; a tag
  `final-antes` está no GitHub.

## SOCORRO (cada problema, a saída em 2 linhas)

| Problema | Saída |
|---|---|
| **Deploy quebrado** (o link dá erro) | Na Vercel, **Instant Rollback** para o deploy anterior (no Hobby, volta só um). Se não alcançar, ache o commit ruim e faça `git revert <commit>` e push |
| **Cota de IA esgotada** (429 ou 503 em tudo) | O app segue no modo demo (respostas gravadas): confira que a demo não depende da IA ao vivo. A chave paga de reserva entra só se o time decidir, com o limite de gasto já posto |
| **`main` quebrada** (`npm run check` vermelho) | `git revert <commit-ruim>` e push (nunca `--force` nem `reset --hard`). O B para de juntar até a `main` voltar a ficar verde |
| **Notebook travado** | O outro notebook assume: `git clone` (ou `git pull`) do projeto, `npm ci`, e `/iniciar` numa conversa nova, dizendo ao Claude que o notebook 2 virou o 1. O estado está em `docs/ESTADO.md`, no GitHub; antes do projeto existir, cole o enunciado de novo. Depois do `/montar`, a Vercel publica pelo push na `main`, sem precisar do login nela |
| **Claude no limite** (lento, repetindo, ou sem cota) | Conversa nova e `/iniciar` (o estado está nos arquivos). Sem cota: troque para o modelo mais rápido (`/model`); sem cota nenhuma, `/login` com a conta de outro integrante no mesmo notebook (o notebook 2 já tem a conta do B) |

## PLANO MANUAL (se o `/iniciar` se comportar mal)

Esqueça o `/iniciar` e rode só os quatro comandos, à mão, na ordem: **`/desafio`** (no `kit-final`), **`/montar`**,
**`/plano`** (no projeto) e, às 13h30, **`/pitch`**. Entre eles, sigam a tabela de horários acima e os gatilhos do
`docs/PLANO.md`. O `/triagem` e o `/checar-demo` continuam valendo se der tempo.
