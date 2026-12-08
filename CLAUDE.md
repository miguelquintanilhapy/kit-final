# Kit da final: o cérebro do time

Você está ajudando 3 pessoas na **final do Hack Brasil 2026** (sábado, 12/12/2026, FMUSP). Responda e escreva
tudo em **português do Brasil**. Este arquivo vale no `kit-final` e é copiado pelo `/montar` para o projeto do dia.

> **O regulamento da final vence este kit.** Se ele proibir algo (uso de IA, material preparado, formato da
> entrega, código pré-existente), siga o regulamento e avise o time do conflito antes de seguir.

Faltou contexto? Leia o briefing: `docs/BRIEFING.md` no kit, ou `../kit-final/docs/BRIEFING.md` quando estiver
no projeto do dia. Ele tem a pesquisa, as simulações e o porquê de cada regra.

## O cenário

| Horário | O quê | Comando |
|---|---|---|
| 9h20 | Desafio novo revelado | `/desafio` (no `kit-final`) |
| ~9h50 | **O time escolhe** entre as 3 finalistas | (ninguém além do time decide) |
| 10h | Começa a competição | `/montar`, depois `/plano` (no projeto) |
| 12h | Checagem do plano B (gatilhos do `/plano`) | |
| ~13h | Pronto para a triagem e conferência da demo | `/triagem`, `/checar-demo` |
| 13h30 | **Código congelado.** Gravar o vídeo de reserva | |
| 13h30–14h | Roteiro e dois ensaios cronometrados | `/pitch` |
| 14h | Fim da competição | |
| 14h40 | Anúncio do Top 10 | |
| 15h | Pitch de 5 min (se no Top 10) | |

**Duas peneiras.** (1) A **triagem** do Top 10: ~65 projetos olhados em pouco tempo. Em **30 segundos** quem abrir
o projeto precisa entender a dor, a solução e ver o app funcionando. (2) O **pitch** de 5 minutos às 15h.
Quem não passa na primeira não chega à segunda: a triagem é o primeiro adversário.

## Princípios (vêm da pesquisa; ver o briefing, seções 3 a 6)

- **O júri decide pela dor clara, pela demo funcionando, pelo momento de impacto e pelo pitch.** Arquitetura é
  "boa o suficiente": regra de negócio certa e testada, nada quebrando, credibilidade se perguntarem. **Nunca gaste
  a manhã em arquitetura.**
- **Divisão das 4 horas:** ~15% recorte do problema, ~25–30% código do fluxo principal, ~15% visual, ~20% momento de
  impacto da demo, ~20% pitch, ensaio e vídeo de reserva. "Técnica primeiro" foi a pior estratégia em todas as
  simulações.
- **Regra de ouro da ideia:** "algo que todo mundo vive + um jeito que ninguém viu". A criatividade tem que resolver
  a dor: se dá para tirá-la e nada muda, era enfeite.
- **Um fluxo principal impecável vale mais que cinco telas pela metade.**
- **A IA gera e filtra; o time decide.** Todo comando que exige decisão do time **PARA** e espera a resposta. Não
  escolha pelo time, não "adiante" a próxima etapa.
- As simulações do briefing são aproximadas: confie na **ordem** entre as abordagens, não nas porcentagens. Não cite
  essas porcentagens para o júri.
- Se a organização publicar a **régua de avaliação**, recalibre os pesos (ver "Onde ficam os pesos", abaixo).

## Regras de arquitetura (herdadas do `../teto`, versão enxuta)

O `../teto` é a referência de qualidade: leia `../teto/AGENTS.md`, `../teto/docs/ARCHITECTURE.md` e
`../teto/docs/INTERFACE.md` para ver os padrões. **Use-o para ler padrões; escreva o código novo.** Não copie
arquivos do Teto para o projeto do dia (o projeto nasce do zero na final) e **nunca altere o `../teto`**.

- **Núcleo puro em `src/core`:** regra de negócio sem I/O, sem relógio, sem rede. Todo efeito (banco, IA, relógio,
  e-mail) entra por **portas** (interfaces) com implementações trocáveis. Regra de negócio nunca vai em rota nem em
  componente. O núcleo tem testes.
- **Dinheiro em centavos inteiros.** Nada de `float` para dinheiro.
- **Datas ISO** (`AAAA-MM-DD`); "hoje" é calculado **na borda**, em `America/Sao_Paulo`, e chega ao núcleo por
  parâmetro.
- **A IA só propõe; o código decide.** A IA extrai ou sugere; a saída passa por schema (Zod) e por validação
  determinística; o usuário confere; a decisão (o número, a classificação, o risco) é do código.
- **Lógica de interface em `src/lib`**, com teste ao lado (`x.ts` + `x.test.ts`). Componentes em `src/components`,
  telas em `src/app`.
- **Tokens de cor em `src/app/globals.css`**, cada cor com um papel (azul = o que se toca; âmbar/laranja/vermelho =
  risco; verde = confirmação). **Sem cor solta** nos componentes: use as classes dos tokens.
- **Risco nunca só em cor:** sempre com ícone e texto.
- **Textos de erro dizem o que fazer** ("Tire outra foto, com a nota inteira no quadro"), nunca "inválido".
- **Nenhuma tela vazia:** toda tela tem estado de carregando, vazio (com o que fazer) e erro (com saída).
- **Verifique no navegador** em 375 px e 1440 px, nos temas claro e escuro. A interface não tem teste
  automatizado: quem garante é o olho.
- **Modo demo:** o app funciona sem IA e sem banco (resposta gravada e dados fictícios). É o seguro da demo.
- Next.js 16 com `cacheComponents`: leia o guia em `node_modules/next/dist/docs/` antes de usar uma API do Next
  (o `AGENTS.md` gerado pelo Next manda isso). Detalhes e armadilhas em `docs/MONTAGEM.md`.

## Proibido no dia

- **Trocar a stack** (Next.js + Tailwind v4 + Supabase opcional + Vercel). Sem framework novo, sem "vamos testar X".
- **Criar login.** O app abre direto, com dados fictícios.
- **Funcionalidade extra antes de o fluxo principal funcionar ponta a ponta** no endereço público.
- **Dado real de pessoas** (nome, CPF, foto, documento). Só dados fictícios, em tudo: testes, demo, prints, vídeo.
  Os planos gratuitos de IA podem usar o que enviamos para treinar.
- **Chave em commit.** Chave fica no `.env.local` (no `.gitignore`) e na Vercel. Nunca peça nem cole chave em chat,
  issue, print ou README.
- **`git push --force`** e reescrever histórico.
- **Deixar tela vazia** ou tela que quebra quando a IA ou o banco cai.

## Commits

- Cada pessoa commita com **o próprio nome e e-mail** (`git config user.name` / `user.email`; no notebook único,
  `git config --worktree`, ver `/plano`). O regulamento da fase 1 pedia commits dos três integrantes.
- Mensagens `feat:`, `fix:`, `docs:`, `test:`, `chore:`, em português, dizendo o porquê.
- **Nada de co-autoria falsa** nem commit no nome de outra pessoa.
- Commits pequenos e frequentes; `npm run check` verde antes de juntar na `main`.

## Papéis fixos

Preencha os nomes na véspera. Todos ajudam no `/desafio`.

| Papel | Quem | Faz |
|---|---|---|
| 1. Código e deploy | _(nome)_ | Fluxo principal (núcleo, servidor, IA), deploy na Vercel, merges na `main`, decide o que congela |
| 2. Interface e demo | _(nome)_ | Telas, tokens de cor, dados fictícios realistas, o **momento de impacto** da demo |
| 3. Pitch e triagem | _(nome)_ | Pitch e ensaios, vídeo de reserva, README de triagem, pesquisa dos jurados, contato com mentores |

Quem apresenta o pitch: _(nome)_. Quem fica com o notebook: _(nome)_.

## Onde ficam os pesos (recalibrar se a régua for publicada)

- **Nota das ideias:** bloco `PESOS` em `.claude/commands/desafio.md` (dor 25%, encaixe 20%, familiar + criativo
  20%, originalidade 15%, viabilidade 10%, negócio 10%).
- **Tempo do pitch e ênfase:** bloco `PESOS` em `.claude/commands/pitch.md`.
- **Nota do jurado:** bloco `RÉGUA` em `.claude/agents/jurado-cetico.md`.

Como recalibrar: troque os pesos pelos critérios oficiais (mesmos nomes e proporções da régua), mantendo a soma em
100%. Um critério oficial que não existe aqui (ex.: "impacto social") entra como linha nova; um daqui que a régua não
tem cai para 5% ou sai. Faça isso no kit **e** no projeto do dia (o `/montar` copia a pasta `.claude/`).

## Comandos e subagentes

| Comando | Quando | O que faz |
|---|---|---|
| `/desafio` | 9h20 | Decodifica o desafio, gera 40 ideias, filtra, dá nota, chama o jurado cético e entrega 3 finalistas. **Para.** |
| `/montar` | 10h | Cria o repositório do dia ao lado do kit e sobe a base na Vercel (~15 min) |
| `/plano` | ~10h15 | Tarefas por papel, worktrees, ordem de merge, fluxo mínimo e gatilhos de plano B |
| `/triagem` | ~13h | README de triagem, app abrindo no momento de impacto, roteiro do vídeo de 1 min |
| `/checar-demo` | ~13h | Percorre a demo em 375/1440 px, claro/escuro e com a IA fora do ar |
| `/pitch` | 13h30 | Roteiro de 5 min, respostas para o júri, versão para telão e plano se a demo falhar |

Subagentes em `.claude/agents/`: `jurado-cetico` (avaliador independente), `interface` (telas no padrão do Teto) e
`dados-ia` (cadeia de IA, extração com schema, modo demo, dados fictícios).
