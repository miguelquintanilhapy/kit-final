# Checklist da final

Equipe **Claude's Plan**: Miguel, Guilherme e Mateus. Imprima ou deixe aberto no celular. Marque com `x` à medida
que fizer. Comandos em **PowerShell 7** (o notebook do dia é Windows).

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
- [ ] Quem fica com cada papel preenchido no `CLAUDE.md` (código e deploy; interface e demo; pitch e triagem), quem
  apresenta e quem fica com o notebook.
- [ ] Simulado de quinta feito **no notebook Windows do dia** (`docs/SIMULADO.md`) e o kit ajustado.

## Véspera (sexta)

Notebook Windows (o de _(nome)_):

- [ ] Carregado, com o carregador na mochila. **Filtro de linha** (extensão com várias tomadas) na mochila.
- [ ] Instalação do README conferida, no **PowerShell 7**:
  - [ ] `$PSVersionTable.PSVersion` começa com 7.
  - [ ] `node -v` (24+), `git --version`, `gh auth status`, `npx vercel whoami`.
  - [ ] `Get-ExecutionPolicy -Scope CurrentUser` responde `RemoteSigned` (senão o `npx` não roda).
  - [ ] `git config --global core.longpaths` responde `true`.
  - [ ] Claude Code abrindo e logado; na pasta do kit, `/` lista `/desafio`, `/montar` etc.
- [ ] `kit-final` e `teto` clonados **lado a lado** e atualizados: `git pull` nos dois.
- [ ] Teste do `create-next-app` numa pasta descartável (enche o cache do npm e acelera o dia), na pasta
  `hackbrasil`:
  - `npx create-next-app@latest teste-vespera --yes --disable-git`
  - depois `Remove-Item teste-vespera -Recurse -Force`
- [ ] Chromium do Playwright instalado (para o `/checar-demo`): `npx playwright install chromium`.
- [ ] Logins feitos no navegador do notebook: GitHub, Vercel, Supabase, Google AI Studio, OpenRouter.
- [ ] Chaves de IA **válidas hoje** (Gemini e OpenRouter), guardadas no **gerenciador de senhas** de quem é dono de
  cada uma. Nunca em arquivo do repositório, chat ou print.
- [ ] Chave paga de reserva: decidida? Se sim, com **limite de gasto rígido** configurado e testado (ver
  `docs/MONTAGEM.md`, etapa 8).
- [ ] Verificação em duas etapas ativa no GitHub, na Vercel e no Supabase (e o celular do 2FA junto no sábado).
- [ ] Notificações desligadas ("Não incomodar" / Assistente de Foco do Windows), abas e favoritos pessoais fora da
  janela da demo.
- [ ] Windows Update pausado até domingo (Configurações → Windows Update → Pausar), para não reiniciar no meio.
- [ ] **4G de reserva:** um celular com dados e roteador (hotspot) testado com o notebook.

Pessoas:

- [ ] Documento com foto e o que o credenciamento pedir.
- [ ] Horário de saída combinado para chegar **antes das 8h30** (as atividades começam às 8h).

## No dia (sábado, 12/12)

**Chegada**

- [ ] FMUSP, Av. Dr. Arnaldo, 455 (metrô **Clínicas**, linha 2-Verde). Atividades a partir das 8h; chegar **antes das
  8h30**.
- [ ] Comida e **água** para o dia (lanche que não suja o teclado); café da manhã antes.
- [ ] Achar a tomada mais próxima e testar a internet do local e o 4G.
- [ ] `git pull` no `kit-final` e no `teto`.
- [ ] Ver o palco, se der: tamanho do telão, luz (tema claro ou escuro?), cabo (HDMI/USB-C) e adaptador para o
  notebook.

**Horários e quem faz o quê**

| Horário | O quê | Quem |
|---|---|---|
| 9h20 | `/desafio` no `kit-final` (papel 3 cola o enunciado em `notas\enunciado.md` e pesquisa jurados e patrocinadores) | Todos |
| ~9h50 | Escolher a ideia (critério de desempate pronto) | Todos |
| 10h | `/montar`, depois `/plano` no projeto | Papel 1 no notebook; todos revisam o plano |
| 10h30–12h | Fluxo principal com testes; tela do momento de impacto; README em rascunho, mentor | Cada um no seu papel |
| **12h** | **Checagem do plano B** (gatilhos do `docs\PLANO.md`) | Papel 1 conduz |
| 12h30 | Fluxo ponta a ponta no link público, ou corte | Papel 1 decide |
| ~13h | `/triagem` (execução técnica visível, README) e `/checar-demo` | Papel 1 (técnica) e papel 3 |
| **13h30** | **Código congelado.** Tag `demo-ok-final`. Gravar o vídeo de reserva. `/pitch` (roteiro) | Papel 3 grava; quem apresenta + todos no roteiro |
| 14h | Fim da competição. Conferir a entrega (link, repositório, vídeo) | Papel 3 |
| 14h–15h | **Dois ensaios cronometrados** (sem mexer no código) | Quem apresenta + todos |
| 14h40 | Anúncio do Top 10 | |
| 15h–16h30 | Pitch (se convidados): app recomeçado, zoom 125–150%, vídeo de reserva aberto numa aba | Quem apresenta |
| 17h30 | Premiação | |

**Antes de entregar (até 14h)**

- [ ] Link público abre numa janela anônima, sem login, no momento de impacto.
- [ ] `npm run check` verde e CI verde no último commit da `main`.
- [ ] README com a manchete na 1ª linha, link, selo da CI, print/GIF, "teste em 30 segundos" e "Execução técnica".
- [ ] Vídeo de reserva gravado, salvo no notebook e num link.
- [ ] `git status` limpo, último commit na `main`, nenhuma chave no repositório.
- [ ] Commits dos três integrantes no histórico, cada um com o próprio nome (`git shortlog -sne`).
- [ ] Repositório com a visibilidade que a entrega pede.
- [ ] Entrega enviada no formato do regulamento, **com confirmação** (print da tela de envio).
