# Kit da final: Hack Brasil 2026

Kit de preparação da equipe **Claude's Plan** (Miguel, Guilherme e Mateus) para a **final do Hack Brasil 2026**
(sábado, 12/12/2026, FMUSP). Ele é o que o Claude Code segue no dia: instruções, comandos, subagentes, a receita de
montagem e os checklists, com o porquê de cada decisão em [docs/BRIEFING.md](docs/BRIEFING.md).

**O que o kit NÃO é:** não contém app nem código de app. O projeto da final é criado **do zero**, num repositório
novo, durante a competição. O kit só diz **como** decidir, montar, apresentar e não quebrar.

> **O regulamento da final vence o kit.** Se ele proibir algo (uso de IA, material preparado, formato da entrega),
> siga o regulamento. Ver [docs/CHECKLIST-DIA.md](docs/CHECKLIST-DIA.md), "Antes de sábado".

## O que tem aqui

```
CLAUDE.md                 o cérebro: cenário, princípios, regras, proibições, papéis e horários (lido sozinho)
.claude/
  settings.json           permissões: libera npm, npx, git, vercel e gh; nega force push, reset --hard, rm -rf, vercel remove
  commands/
    iniciar.md            /iniciar      o condutor do dia (notebook 1): lê o estado e a hora, faz só a próxima fase
    status.md             /status       onde estamos, em 5 linhas, sem executar nada (é o que o B usa)
    desafio.md            /desafio      9h20: do enunciado às 3 finalistas (para e espera o time)
    montar.md             /montar       10h: repositório novo e base no ar na Vercel em ~15 min
    plano.md              /plano        tarefas de A, B e C, branches, ordem de merge, gatilhos de plano B
    triagem.md            /triagem      ~13h: execução técnica visível, README, app abrindo no impacto, vídeo
    checar-demo.md        /checar-demo  ~13h: a demo em 375/1440 px, claro/escuro e com a IA fora do ar
    pitch.md              /pitch        13h30: roteiro de 5 min (com e sem slides), perguntas, plano se a demo falhar
  agents/
    jurado-cetico.md      avaliador independente (ideias, triagem e pitch)
    interface.md          telas no padrão do ../teto
    dados-ia.md           cadeia de IA com fallback, modo demo e dados fictícios
docs/
  BRIEFING.md             pesquisa, simulações e decisões (a fonte da verdade)
  MONTAGEM.md             receita em PowerShell: Next.js + Tailwind v4 + (Supabase) + Vercel, pronto por etapa
  SABADO.md               o dia em uma página: comece por aqui
  CHECKLIST-DIA.md        antes de sábado, véspera e o dia
  SIMULADO.md             o ensaio de quinta e como ajustar o kit depois
  TETO-CRESCIMENTO.md     modo Teto: onde o Teto pode crescer (só ideias, sem código)
  TESTE-DESAFIO.md        o teste do /desafio com um desafio antigo de finanças
  TESTE-USO.md            o teste de uso do kit em 8 cenários (09/12) e o que fica para o Windows
  modelos/
    README-projeto.md     modelo de README de entrega (triagem)
    roteiro-pitch.md      modelo do roteiro de pitch
```

O `../teto` (projeto da fase 1) fica ao lado, **só para leitura**: é a referência de arquitetura e de interface.
Não altere nada nele.

**Modo Teto:** se a final pedir para **evoluir o Teto** em vez de criar um projeto (o repositório está bloqueado até
a final e pode ser liberado lá), o `/desafio` pergunta isso primeiro e o kit muda de modo: funcionalidades para o
Teto, uma branch no `../teto` a partir da `main`, e o `../teto/AGENTS.md` como regra principal. Os dois notebooks
ficam com o Teto rodando desde a véspera (ver [CHECKLIST-DIA](docs/CHECKLIST-DIA.md)), **sem nenhum código escrito
nele antes da final**. Uma trava protege o Teto: o `/montar` só cria tag, branch e pull request no repositório
real em 12/12 e depois de um "sim" explícito do time sobre a liberação; em qualquer ensaio, trabalha numa cópia
local sem remoto.

**Enunciado fechado (modo especificação):** se o desafio já diz o que construir (especificação, API, integração com
a API do patrocinador, testes automáticos), o `/desafio` não gera ideias: transforma o enunciado em requisitos com
critério de aceite, lista as ambiguidades para perguntar cedo, planeja um teste por requisito (escrito antes do
código) e só então propõe um diferencial que não arrisca requisito. O README entregue mostra a tabela requisito →
como foi atendido → teste.

**No dia: 3 pessoas, 2 notebooks.** O **A** (notebook 1) roda `/desafio`, `/montar` e `/plano` (pelo `/iniciar`), faz o fluxo
principal, os testes, o deploy, os merges e o `/triagem`. O **B** (notebook 2) clona o repositório do projeto e faz a
interface, os dados fictícios e o momento de impacto numa branch própria. O **C** (só celular) pesquisa, conversa com
mentores, escreve o pitch, testa o app no celular, grava o vídeo de reserva e apresenta. Detalhes no `CLAUDE.md`.

## Instalação nos dois notebooks (Windows)

Os dois notebooks do dia são **Windows**. Faça os passos 1 a 11 **nos dois** (o 1, do A, e o 2, do B), cada um com
as contas de quem vai usá-lo. Os comandos são do **PowerShell 7**. Tudo com caminhos relativos: nada depende de um
computador específico. Faça na véspera, com calma.

1. **PowerShell 7** (o Windows vem com o 5.1, que se comporta diferente). No PowerShell que já existe:

   ```powershell
   winget install --id Microsoft.PowerShell -e
   ```

   Depois abra o **PowerShell 7** (no Windows Terminal, deixe-o como perfil padrão). Confira com
   `$PSVersionTable.PSVersion` (tem que começar com 7). Daqui em diante, tudo nele.

2. **Git for Windows** (o Claude Code também precisa dele):

   ```powershell
   winget install --id Git.Git -e
   ```

   Feche e abra o terminal. Configure com o **seu** nome e o e-mail **noreply** da **sua** conta do GitHub (github.com → Settings →
   Emails; o e-mail pessoal não fica público no histórico), e libere caminhos
   longos (o `node_modules` passa de 260 caracteres):

   ```powershell
   git config --global user.name "Seu Nome"
   ```

   ```powershell
   git config --global user.email "<id>+<seu-usuario>@users.noreply.github.com"
   ```

   ```powershell
   git config --global core.longpaths true
   ```

3. **Node.js LTS** (24 ou mais nova):

   ```powershell
   winget install --id OpenJS.NodeJS.LTS -e
   ```

   Feche e abra o terminal e confira com `node -v`.

4. **Permitir os scripts do npm** (`npm` e `npx` são scripts `.ps1`; sem isto o PowerShell recusa com "a execução
   de scripts foi desabilitada"):

   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
   ```

5. **Claude Code** (terminal) ou o **app desktop do Claude** (que inclui o Claude Code): siga a instalação para
   Windows em <https://claude.ai/download>. Entre com a conta de quem vai ficar com aquele notebook (A ou B). Confira abrindo uma
   sessão na pasta do kit e digitando `/`: os comandos `/desafio`, `/montar` etc. aparecem na lista.

6. **GitHub CLI** (acelera o `/montar`):

   ```powershell
   winget install --id GitHub.cli -e
   ```

   ```powershell
   gh auth login
   ```

   Cada notebook com a conta do GitHub de quem o usa: o `gh` do notebook 1 com a do A, o do notebook 2 com a do B.

7. **Vercel** (só no notebook 1: quem faz o deploy é o A): a linha de comando roda por `npx vercel` (sem
   instalar). Faça o login uma vez:

   ```powershell
   npx vercel login
   ```

8. **Clonar o kit e o Teto lado a lado**, numa pasta só (o projeto do dia nasce ao lado deles):

   ```powershell
   New-Item -ItemType Directory hackbrasil
   ```

   ```powershell
   Set-Location hackbrasil
   ```

   ```powershell
   git clone https://github.com/miguelquintanilhapy/kit-final.git
   ```

   ```powershell
   git clone https://github.com/miguelquintanilhapy/teto.git
   ```

   Resultado: `hackbrasil\kit-final`, `hackbrasil\teto` e, no sábado, `hackbrasil\<projeto-do-dia>`.

9. **Navegador para o `/checar-demo`** (baixa ~150 MB; faça em casa; obrigatório no notebook 2, que roda o
   `/checar-demo`):

   ```powershell
   npx playwright install chromium
   ```

10. **Logins no navegador:** GitHub nos dois. No notebook 1, também Vercel, Supabase (se for usar banco), Google AI
    Studio (chave do Gemini, com um Gmail pessoal) e OpenRouter: as chaves ficam só no notebook 1. Ative a
    verificação em duas etapas no GitHub, na Vercel e no Supabase.

11. **Acesso aos repositórios:** as contas do A e do B precisam clonar o `kit-final` e o `teto` (se forem
    privados, o dono convida as duas contas em Settings → Collaborators). No sábado, o A convida o B e o C para o
    repositório do projeto (etapa 6 da MONTAGEM). Confira, no notebook 2, na pasta `hackbrasil`:
    `git -C kit-final pull` e `git -C teto pull` funcionam sem pedir senha.

**O celular do C** (ele não tem notebook): bateria cheia e carregador portátil; o GitHub logado no navegador, com a
verificação em duas etapas; Google Docs e Google Slides instalados; gravação de tela testada (com o som do
microfone, se o vídeo for narrado); dados móveis para testar o app fora do Wi-Fi do evento.

O que muda entre bash e PowerShell (cópia de arquivos, variáveis de ambiente, fim de linha, `&&`, `curl`): tabela no
fim de [docs/MONTAGEM.md](docs/MONTAGEM.md).

### Onde guardar as chaves

- No **gerenciador de senhas** de quem é dono da chave (Bitwarden, 1Password, o do navegador). **Nunca** no
  repositório, em arquivo solto, em chat, issue, print ou README.
- No dia, a chave vai direto para o `.env.local` do projeto (ignorado pelo git) e para as variáveis da Vercel, colada
  por quem a tem.
- Chave do OpenRouter: expiração curta e limite de crédito baixo (os modelos `:free` têm cota diária por conta, que
  acaba no meio do dia).
- **Chave paga de reserva** (o time ainda decide): só com **limite de gasto rígido** (crédito pré-pago de alguns
  dólares no OpenRouter, ou um teto que bloqueie no Google; alerta de orçamento não é limite). Detalhes na etapa 8
  da [MONTAGEM](docs/MONTAGEM.md).
- Vazou? Gere outra no painel do provedor na hora e apague a antiga.

## Como usar no dia

No notebook 1, abra o Claude Code **na pasta `kit-final`** (ele lê o `CLAUDE.md` sozinho; na primeira vez, aceite a
pergunta de confiança da pasta, senão as permissões do `.claude/settings.json` não valem). **O dia começa com
`/iniciar`**: ele lê o estado e a hora, faz só a próxima fase e diz o próximo passo; rode-o de novo a cada fase. **Se
travar, conversa nova e `/iniciar` de novo**: o estado está nos arquivos (`notas/` e, depois, `docs/` do projeto).
O B, no notebook 2, usa `/status` para saber onde o time está. Se o `/iniciar` se comportar mal, há o PLANO MANUAL no
[CHECKLIST-DIA](docs/CHECKLIST-DIA.md): `/desafio`, `/montar`, `/plano` e `/pitch` à mão. O notebook 2 só entra
depois do `/plano`, já na pasta do projeto clonado.

| Horário | Onde | O quê |
|---|---|---|
| 8h (chegar antes das 8h30) | FMUSP | Atividades começam. Tomada, internet, 4G testado. `git pull` no kit e no teto |
| 9h20 | notebook 1, `kit-final` | **`/iniciar`**: modo, enunciado (o C fotografa o slide e manda; o A cola na conversa), cenário, lista do C e **`/desafio`** |
| ~9h50 | — | **O time escolhe** uma das 3 finalistas (o comando para e espera) |
| 10h | notebook 1, `kit-final` | **`/montar <nome-do-projeto>`**: cria `..\<nome>` e sobe a base na Vercel (~15 min); o C pesquisa jurados e começa o pitch |
| ~10h15 | notebook 1, `..\<nome>` (sessão nova do Claude Code) | **`/plano`**: tarefas de A, B e C, branches, gatilhos de plano B. Depois, o B clona o repositório no notebook 2 |
| 10h30–12h | notebook 1 na `main`; notebook 2 na branch do B; C no celular | Fluxo principal com testes (A), tela do momento de impacto (B), pitch, mentor e teste no celular (C) |
| **12h** | notebook 1 e celular | **Checagem do plano B** (tabela do `docs\PLANO.md`) |
| ~13h | notebook 1 e notebook 2 | **`/triagem`** no 1 (execução técnica visível, README) e **`/checar-demo`** no 2 |
| **13h30** | notebook 1 e celular | **Código congelado.** O C grava o vídeo de reserva. **`/pitch`** no notebook 1, com o C |
| 14h | — | Fim da competição: entrega conferida (link, repositório, vídeo) |
| 14h–15h | — | Dois ensaios cronometrados do pitch (sem mexer no código) |
| 14h40 | — | Anúncio do Top 10 |
| 15h–16h30 | palco | Pitches de 5 min (se convidados) |
| 17h30 | — | Premiação |

Detalhe de cada horário e de quem faz o quê: [docs/CHECKLIST-DIA.md](docs/CHECKLIST-DIA.md). Papéis: `CLAUDE.md`.

## Antes de sábado

1. **Credenciamento dos três (Miguel, Guilherme e Mateus) até 10/12 às 23h59.**
2. Registrar as respostas da organização (IA, material preparado, desafio único ou por trilha, formato da entrega,
   critérios) na seção 11 do [briefing](docs/BRIEFING.md) e no [checklist](docs/CHECKLIST-DIA.md). Se a régua de
   avaliação vier, recalibrar os pesos (o `CLAUDE.md` diz onde ficam e como mudar).
3. Preencher quem é A, B e C no `CLAUDE.md`.
4. Preparar os dois notebooks (passos 1 a 11 acima) e o celular do C.
5. Fazer o [simulado de quinta](docs/SIMULADO.md), **com os dois notebooks e o celular do dia**, e ajustar o kit com
   o que ele mostrar.

## Regras do repositório

- Só ferramentas: nenhum código de app, nenhuma chave, nenhum dado real.
- `notas/` (o que o `/desafio` produz no dia ou no simulado) fica fora do git.
- Commits com o nome e o e-mail da própria pessoa, mensagens `feat:`/`fix:`/`docs:` em português.
