# Kit da final: Hack Brasil 2026

Kit de preparação da nossa equipe para a **final do Hack Brasil 2026** (sábado, 12/12/2026, FMUSP). Ele é o que o
Claude Code segue no dia: instruções, comandos, subagentes, a receita de montagem e os checklists, com o porquê de
cada decisão em [docs/BRIEFING.md](docs/BRIEFING.md).

**O que o kit NÃO é:** não contém app nem código de app. O projeto da final é criado **do zero**, num repositório
novo, durante a competição. O kit só diz **como** decidir, montar, apresentar e não quebrar.

> **O regulamento da final vence o kit.** Se ele proibir algo (uso de IA, material preparado, formato da entrega),
> siga o regulamento. Ver [docs/CHECKLIST-DIA.md](docs/CHECKLIST-DIA.md), "Antes de sábado".

## O que tem aqui

```
CLAUDE.md                 o cérebro: cenário, princípios, regras, proibições, papéis e horários (lido sozinho)
.claude/
  commands/
    desafio.md            /desafio      9h20: do enunciado às 3 finalistas (para e espera o time)
    montar.md             /montar       10h: repositório novo e base no ar na Vercel em ~15 min
    plano.md              /plano        tarefas por papel, worktrees, ordem de merge, gatilhos de plano B
    triagem.md            /triagem      ~13h: README de triagem, app abrindo no impacto, roteiro do vídeo
    checar-demo.md        /checar-demo  ~13h: a demo em 375/1440 px, claro/escuro e com a IA fora do ar
    pitch.md              /pitch        13h30: roteiro de 5 min, perguntas do júri, telão, plano se a demo falhar
  agents/
    jurado-cetico.md      avaliador independente (ideias, triagem e pitch)
    interface.md          telas no padrão do ../teto
    dados-ia.md           cadeia de IA com fallback, modo demo e dados fictícios
docs/
  BRIEFING.md             pesquisa, simulações e decisões (a fonte da verdade)
  MONTAGEM.md             receita: Next.js + Tailwind v4 + (Supabase) + Vercel, com critério de pronto por etapa
  CHECKLIST-DIA.md        antes de sábado, véspera e o dia
  SIMULADO.md             o ensaio de quinta e como ajustar o kit depois
  modelos/
    README-projeto.md     modelo de README de entrega (triagem)
    roteiro-pitch.md      modelo do roteiro de pitch
```

O `../teto` (projeto da fase 1) fica ao lado, **só para leitura**: é a referência de arquitetura e de interface.
Não altere nada nele.

## Instalação num notebook novo

Tudo com caminhos relativos: nada depende de um computador específico. Faça na véspera, com calma.

1. **Git:** <https://git-scm.com/downloads>. Configure com o seu nome e o e-mail da sua conta do GitHub:

   ```bash
   git config --global user.name "Seu Nome"
   ```

   ```bash
   git config --global user.email "email-da-sua-conta-do-github@exemplo.com"
   ```

2. **Node.js LTS** (24 ou mais nova): <https://nodejs.org>. Confira com `node -v`.
3. **Claude Code** (terminal) ou o **app desktop do Claude** (que inclui o Claude Code):
   <https://claude.ai/download>. Entre com a conta de quem vai ficar com o notebook. Confira abrindo uma sessão na
   pasta do kit e digitando `/` : os comandos `/desafio`, `/montar` etc. aparecem na lista.
4. **GitHub CLI** (opcional, acelera o `/montar`): <https://cli.github.com>, depois `gh auth login`.
5. **Vercel:** a linha de comando roda por `npx vercel` (sem instalar). Faça o login uma vez:

   ```bash
   npx vercel login
   ```

6. **Clonar o kit e o Teto lado a lado**, numa pasta só (o projeto do dia nasce ao lado deles):

   ```bash
   mkdir hackbrasil
   cd hackbrasil
   git clone https://github.com/miguelquintanilhapy/kit-final.git
   git clone https://github.com/miguelquintanilhapy/teto.git
   ```

   Resultado: `hackbrasil/kit-final`, `hackbrasil/teto` e, no sábado, `hackbrasil/<projeto-do-dia>`.
7. **Navegador para o `/checar-demo`:** `npx playwright install chromium` (baixa ~150 MB; faça em casa).
8. **Logins no navegador:** GitHub, Vercel, Supabase (se for usar banco), Google AI Studio (chave do Gemini, com um
   Gmail pessoal) e OpenRouter. Ative a verificação em duas etapas no GitHub, na Vercel e no Supabase.

### Onde guardar as chaves

- No **gerenciador de senhas** de quem é dono da chave (Bitwarden, 1Password, o do navegador). **Nunca** no
  repositório, em arquivo solto, em chat, issue, print ou README.
- No dia, a chave vai direto para o `.env.local` do projeto (ignorado pelo git) e para as variáveis da Vercel, colada
  por quem a tem.
- Chave do OpenRouter: expiração curta e limite de crédito baixo. A chave **paga de reserva** com limite baixo
  (alguns dólares), só para o caso de as cotas gratuitas acabarem.
- Vazou? Gere outra no painel do provedor na hora e apague a antiga.

## Como usar no dia

Abra o Claude Code **na pasta `kit-final`** (ele lê o `CLAUDE.md` sozinho).

| Horário | Onde | O quê |
|---|---|---|
| Antes das 8h30 | FMUSP | Chegar, tomada, internet, 4G testado. `git pull` no kit e no teto |
| 9h20 | `kit-final` | Colar o enunciado em `notas/enunciado.md` e rodar **`/desafio`** |
| ~9h50 | — | **O time escolhe** uma das 3 finalistas (o comando para e espera) |
| 10h | `kit-final` | **`/montar <nome-do-projeto>`**: cria `../<nome>` e sobe a base na Vercel (~15 min) |
| ~10h15 | `../<nome>` (sessão nova do Claude Code) | **`/plano`**: tarefas por papel, worktrees, gatilhos de plano B |
| 10h30–12h | cada um no seu worktree | Fluxo principal, tela do momento de impacto, README e pitch em rascunho |
| **12h** | `../<nome>` | **Checagem do plano B** (tabela do `docs/PLANO.md`) |
| ~13h | `../<nome>` | **`/triagem`** e **`/checar-demo`** |
| **13h30** | — | **Código congelado.** Gravar o vídeo de reserva |
| 13h30–14h | `../<nome>` | **`/pitch`** e dois ensaios cronometrados |
| 14h | — | Entrega conferida (link, repositório, vídeo) |

Detalhe de cada horário e de quem faz o quê: [docs/CHECKLIST-DIA.md](docs/CHECKLIST-DIA.md). Papéis: `CLAUDE.md`.

## Antes de sábado

1. Ler o regulamento e preencher o "Antes de sábado" do [checklist](docs/CHECKLIST-DIA.md) (IA permitida? material
   preparado? formato da entrega?). **Credenciamento dos três até 10/12 às 23h59.**
2. Preencher os nomes dos papéis no `CLAUDE.md`.
3. Fazer o [simulado de quinta](docs/SIMULADO.md) e ajustar o kit com o que ele mostrar.
4. Se a organização publicar a régua de avaliação: recalibrar os pesos (o `CLAUDE.md` diz onde ficam e como mudar).

## Regras do repositório

- Só ferramentas: nenhum código de app, nenhuma chave, nenhum dado real.
- `notas/` (o que o `/desafio` produz no dia ou no simulado) fica fora do git.
- Commits com o nome e o e-mail da própria pessoa, mensagens `feat:`/`fix:`/`docs:` em português.
