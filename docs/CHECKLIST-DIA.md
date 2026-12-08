# Checklist da final

Imprima ou deixe aberto no celular. Marque com `x` à medida que fizer.

## Antes de sábado

- [ ] **Ler o regulamento da final** e anotar aqui as respostas (se o regulamento proibir algo, ele vence o kit):
  - [ ] Pode usar IA na fase presencial? _(sim/não/como)_
  - [ ] Pode levar material preparado (este kit: instruções e receita, sem código de app)? _(sim/não)_
  - [ ] Formato da entrega: repositório (público ou privado?), link do app, vídeo (duração?), slides? _(anotar)_
  - [ ] A régua de avaliação foi publicada? Se sim, recalibrar os pesos (ver `CLAUDE.md`, "Onde ficam os pesos").
  - [ ] Pode usar código escrito antes do evento (bibliotecas, sim; o nosso Teto, provavelmente não)? _(anotar)_
- [ ] **Credenciamento dos três até 10/12 às 23h59** (cada integrante faz o seu).
  - [ ] Pessoa 1 _(nome)_
  - [ ] Pessoa 2 _(nome)_
  - [ ] Pessoa 3 _(nome)_
- [ ] Nomes preenchidos nos papéis do `CLAUDE.md` (código e deploy; interface e demo; pitch e triagem), quem
  apresenta e quem fica com o notebook.
- [ ] Simulado de quinta feito (`docs/SIMULADO.md`) e o kit ajustado com o que ele mostrou.

## Véspera (sexta)

Notebook (o de _(nome)_):

- [ ] Carregado, com o carregador na mochila. **Filtro de linha** (extensão com várias tomadas) na mochila.
- [ ] Instalação do README conferida: `node -v` (24+), `git --version`, `gh auth status`, `npx vercel whoami`,
  Claude Code abrindo e logado.
- [ ] `kit-final` e `teto` clonados **lado a lado** e atualizados: `git pull` nos dois.
- [ ] Teste do `create-next-app` feito numa pasta descartável (deixa o cache do npm cheio e acelera o dia):
  `npx create-next-app@latest teste-vespera --yes --disable-git`, depois apague a pasta.
- [ ] Chromium do Playwright instalado (para o `/checar-demo`): `npx playwright install chromium`.
- [ ] Logins feitos no navegador do notebook: GitHub, Vercel, Supabase, Google AI Studio, OpenRouter.
- [ ] Chaves de IA **válidas hoje** (Gemini e OpenRouter; a paga de reserva com limite de crédito baixo), guardadas
  no **gerenciador de senhas** de quem é dono de cada uma. Nunca em arquivo do repositório, chat ou print.
- [ ] Verificação em duas etapas ativa no GitHub, na Vercel e no Supabase (e o celular do 2FA junto no sábado).
- [ ] Notificações desligadas (modo "não perturbe"), abas e favoritos pessoais fora da janela da demo.
- [ ] **4G de reserva:** um celular com dados e roteador (hotspot) testado com o notebook.

Pessoas:

- [ ] Documento com foto e o que o credenciamento pedir.
- [ ] Horário de saída combinado para chegar **antes das 8h30**.

## No dia (sábado, 12/12)

**Chegada**

- [ ] FMUSP, Av. Dr. Arnaldo, 455 (metrô **Clínicas**, linha 2-Verde). Chegar **antes das 8h30**.
- [ ] Comida e **água** para o dia (lanche que não suja o teclado); café da manhã antes.
- [ ] Achar a tomada mais próxima e testar a internet do local e o 4G.
- [ ] Ver a sala do pitch, se der: tamanho do telão, luz (tema claro ou escuro?), cabo (HDMI/USB-C) e adaptador.

**Horários e quem faz o quê**

| Horário | O quê | Quem |
|---|---|---|
| 9h20 | `/desafio` no `kit-final` (papel 3 cola o enunciado em `notas/enunciado.md` e pesquisa os jurados) | Todos |
| ~9h50 | Escolher a ideia (critério de desempate pronto) | Todos |
| 10h | `/montar`, depois `/plano` no projeto | Papel 1 no notebook; todos revisam o plano |
| 10h30–12h | Fluxo principal; tela do momento de impacto; README e pitch em rascunho, mentor | Cada um no seu papel |
| **12h** | **Checagem do plano B** (gatilhos do `docs/PLANO.md`) | Papel 1 conduz |
| 12h30 | Fluxo ponta a ponta no link público, ou corte | Papel 1 decide |
| ~13h | `/triagem` e `/checar-demo` | Papéis 2 e 3 |
| **13h30** | **Código congelado.** Gravar o vídeo de reserva | Papel 3 grava |
| 13h30–14h | `/pitch` e **dois ensaios cronometrados** | Quem apresenta + todos |
| 14h | Fim. Conferir a entrega (link, repositório, vídeo) | Papel 3 |
| 14h40 | Top 10 | |
| 15h | Pitch (se no Top 10): app recomeçado, zoom 125–150%, vídeo de reserva aberto numa aba | Quem apresenta |

**Antes de entregar (até 14h)**

- [ ] Link público abre numa janela anônima, sem login, no momento de impacto.
- [ ] README com a manchete na 1ª linha, link, print/GIF, "teste em 30 segundos".
- [ ] Vídeo de reserva gravado, salvo no notebook e num link.
- [ ] `git status` limpo, último commit na `main`, CI verde, nenhuma chave no repositório.
- [ ] Commits dos três integrantes no histórico, cada um com o próprio nome.
- [ ] Repositório com a visibilidade que a entrega pede.
- [ ] Entrega enviada no formato do regulamento, **com confirmação** (print da tela de envio).
