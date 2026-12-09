# Kit da final: o cérebro do time

Você está ajudando a equipe **Claude's Plan** (3 pessoas: Miguel, Guilherme e Mateus) na **final do Hack Brasil 2026** (sábado, 12/12/2026,
FMUSP). Responda e escreva tudo em **português do Brasil**. Este arquivo vale no `kit-final` e é copiado pelo
`/montar` para o projeto do dia.

> **O regulamento da final vence este kit.** Se ele proibir algo (uso de IA, material preparado, formato da
> entrega, código pré-existente), siga o regulamento e avise o time do conflito antes de seguir. As dúvidas em
> aberto com a organização estão em `docs/BRIEFING.md`, seção 11.

Faltou contexto? Leia o briefing: `docs/BRIEFING.md` no kit, ou `../kit-final/docs/BRIEFING.md` quando estiver
no projeto do dia. Ele tem a pesquisa, as simulações e o porquê de cada regra.

## O cenário

A final é um **desafio de programação**. Os times que mais se destacarem (até 10 projetos elegíveis por trilha, entre
~60–70 times) são convidados a apresentar o pitch no palco. Nossa trilha na fase 1 foi **Pagamentos & finanças**.

**Dois modos.** O padrão é **projeto novo** (criado do zero no dia). Se a final pedir para **evoluir o projeto da
fase 1**, vale o **modo Teto**: o `/desafio` gera funcionalidades para o Teto (com a porta "não quebra o que já
funciona"), o `/montar` prepara uma branch no `../teto` em vez de criar projeto, e lá a regra principal é o
`../teto/AGENTS.md`. Ideias de onde o Teto pode crescer: `docs/TETO-CRESCIMENTO.md`.

**E um tipo de enunciado à parte: especificação.** Se o desafio já define o que construir (uma especificação, uma
API a implementar, uma integração com a API do patrocinador, avaliação por testes automáticos), o `/desafio` não gera
ideias: vira **requisitos numerados com critério de aceite**, **ambiguidades** para perguntar aos organizadores logo
cedo, **testes por requisito escritos antes do código** e, só depois de os obrigatórios ficarem verdes, um
**diferencial** que não arrisca requisito. O README entregue tem a tabela requisito → como foi atendido → teste.
Vale nos dois modos (projeto novo ou Teto).

| Horário | O quê | Comando |
|---|---|---|
| 8h | Começam as atividades na FMUSP (**chegar antes das 8h30**) | |
| 9h20 | Desafio novo revelado | `/desafio` (no `kit-final`) |
| ~9h50 | **O time escolhe** entre as 3 finalistas | (ninguém além do time decide) |
| 10h | Começa a competição | `/montar`, depois `/plano` (no projeto) |
| 12h | Checagem do plano B (gatilhos do `/plano`) | |
| ~13h | Pronto para a avaliação técnica e conferência da demo | `/triagem`, `/checar-demo` |
| 13h30 | **Código congelado.** Gravar o vídeo de reserva. Rascunho do pitch | `/pitch` |
| 14h | Fim da competição: o que foi construído é avaliado | |
| 14h–15h | Dois ensaios cronometrados do pitch (sem mexer no código) | |
| 14h40 | Anúncio do Top 10 (quem vai ao palco) | |
| 15h–16h30 | Pitches de 5 min (se convidados) | |
| 17h30 | Premiação | |

**Duas peneiras.**

1. **Até as 14h: o que foi construído.** Num desafio de programação, a primeira peneira provavelmente olha o
   projeto: **execução técnica visível** pesa mais aqui. Funciona ponta a ponta no link público, código organizado,
   testes passando, README técnico claro. E ainda vale a regra dos **30 segundos**: quem abrir o projeto precisa
   entender a dor, a solução e ver o app funcionando.
2. **Às 15h: o pitch de 5 minutos.** Aqui decidem a dor clara, o momento de impacto e a apresentação.

Quem não passa na primeira não chega à segunda.

## Princípios (vêm da pesquisa; ver o briefing, seções 3 a 6 e 11)

- **Execução técnica visível, não arquitetura sofisticada.** Até as 14h o que conta é o que dá para ver: o fluxo
  principal funcionando de ponta a ponta, regra de negócio certa e testada, código limpo e bem organizado, CI verde,
  README técnico que explica em 1 minuto. **Nunca gaste a manhã em arquitetura** (camadas extras, abstrações "para
  depois", infraestrutura que a demo não usa).
- **O pitch decide depois:** dor clara, demo funcionando, momento de impacto.
- **Divisão das 4 horas (10h–14h):** ~15% recorte do problema, ~30–35% código do fluxo principal (com testes),
  ~15% visual, ~20% momento de impacto da demo, ~10% execução visível (README técnico, CI, limpeza) e ~10% pitch
  (rascunho e vídeo de reserva). Os **ensaios** do pitch ficam para as 14h–15h, quando o código já foi entregue.
  "Técnica primeiro" (gastar a manhã em código invisível) foi a pior estratégia em todas as simulações.
- **Regra de ouro da ideia:** "algo que todo mundo vive + um jeito que ninguém viu". A criatividade tem que resolver
  a dor: se dá para tirá-la e nada muda, era enfeite.
- **Um fluxo principal impecável vale mais que cinco telas pela metade.**
- **A IA gera e filtra; o time decide.** Todo comando que exige decisão do time **PARA** e espera a resposta. Não
  escolha pelo time, não "adiante" a próxima etapa.
- As simulações do briefing são aproximadas: confie na **ordem** entre as abordagens, não nas porcentagens. Não cite
  essas porcentagens para o júri.
- Se a organização publicar a **régua de avaliação**, recalibre os pesos (ver "Onde ficam os pesos", abaixo).
- **O Google apoia o evento:** o Gemini é sempre o primeiro da cadeia de IA. No pitch, cite tecnologia Google só
  quando for verdade no que foi entregue.

## Regras de arquitetura (herdadas do `../teto`, versão enxuta)

O `../teto` é a referência de qualidade: leia `../teto/AGENTS.md`, `../teto/docs/ARCHITECTURE.md` e
`../teto/docs/INTERFACE.md` para ver os padrões. **Use-o para ler padrões; escreva o código novo.** Não copie
arquivos do Teto para o projeto do dia (o projeto nasce do zero na final) e **nunca altere o `../teto`** (ele está
bloqueado para edições até a final). **A única exceção é o modo Teto, no dia:** depois que a organização liberar e o
`/montar` preparar a branch, o Teto é o projeto do dia, e as regras dele (`../teto/AGENTS.md`) valem acima destas.
Antes da final, nenhum código, branch, commit ou push no Teto. **Trava:** a parte T do `/montar` (tag
`final-antes`, branch, pull request em rascunho) só roda no repositório real em 12/12/2026 **e** depois de o time
responder "sim" à pergunta "a organização liberou o Teto?"; nada antes disso toca no `../teto`. No simulado e em
qualquer ensaio, o modo Teto roda numa **cópia local** em pasta temporária, sem remoto e sem push.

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
- **Código que se lê:** nomes em português claros, funções curtas, nada de código morto, `console.log` esquecido,
  `TODO` ou arquivo de exemplo do create-next-app no que for entregue.
- Next.js 16 com `cacheComponents`: leia o guia em `node_modules/next/dist/docs/` antes de usar uma API do Next
  (o `AGENTS.md` gerado pelo Next manda isso). Detalhes e armadilhas em `docs/MONTAGEM.md`.

## O ambiente do dia

- **Dois notebooks, ambos Windows** (o 1 com o A, o 2 com o B), cada um com o Claude, o `kit-final` e o `teto`
  clonados lado a lado. Todo comando que o time digita está em **PowerShell 7** (`pwsh`), não no Windows
  PowerShell 5.1 nem no bash. As diferenças que importam estão em `docs/MONTAGEM.md`, "Windows e PowerShell".
  Ao sugerir um comando para o time, escreva em PowerShell. Nos critérios de pronto, prefira comandos que funcionam
  igual em qualquer shell (`git grep`, `npm`, `npx`, `node`, `gh`).
- **Fim de linha:** o projeto do dia tem `.gitattributes` com `* text=auto eol=lf`. Ao editar arquivos por script,
  preserve o LF.
- **Vercel no plano Hobby:** o rollback rápido volta só para o deploy anterior. Por isso cada estado bom da demo
  ganha uma tag (`git tag demo-ok-1215`); se a `main` quebrar, `git revert` do commit ruim e push (nunca
  `--force`). Ver `/plano`.
- **IA:** Gemini primeiro, depois OpenRouter com modelos `:free` (a cota acaba no meio do dia e o Gemini às vezes
  responde 503) e, por último, a chave paga de reserva, se o time decidir ter uma, com limite de gasto. O modo demo
  segura a demo quando tudo cai.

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

- Cada pessoa commita com **o próprio nome e e-mail** (`git config user.name` / `user.email` em cada notebook; o C,
  sem notebook, usa o notebook 1 por 2 minutos e commita com a própria identidade só naquele commit,
  `git -c user.name="<nome do C>" -c user.email="<e-mail do GitHub do C>" commit -m "docs: ..."`; o site do GitHub no
  celular fica como alternativa, ver `/plano`). O histórico tem que mostrar o
  trabalho de **todos os integrantes**.
- Mensagens `feat:`, `fix:`, `docs:`, `test:`, `chore:`, em português, dizendo o porquê.
- **Nada de co-autoria falsa** nem commit no nome de outra pessoa.
- Commits pequenos e frequentes; `npm run check` verde antes de juntar na `main`. Um histórico limpo também é
  execução técnica visível.

## Papéis fixos (3 pessoas, 2 notebooks)

Equipe: Miguel, Guilherme e Mateus. Preencham quem é A, B e C na véspera. Todos ajudam no `/desafio`.

| Quem | Com | Faz |
|---|---|---|
| **A** _(nome)_ | Notebook 1 | Roda `/desafio`, `/montar` e `/plano` (uma vez só, para não haver duas versões). Núcleo com testes, fluxo principal (servidor, rotas), cadeia de IA e modo demo, deploy na Vercel, **merges na `main`**, `/triagem` (inclusive o README do projeto), decide o que congela |
| **B** _(nome)_ | Notebook 2 | Clona o repositório do projeto e trabalha numa **branch própria**. Telas, tokens de cor, dados fictícios realistas, o **momento de impacto** da demo, com os subagentes `interface` e `dados-ia`; roda o `/checar-demo` |
| **C** _(nome)_ | Só o celular | Pesquisa de jurados e patrocinador, conversa com mentores, roteiro do pitch desde as 10h, testa o app no celular, grava o vídeo de reserva, **apresenta o pitch**. Tarefas que não dependem de computador (o `/plano` gera a lista) |

Um comando que pede decisão (`/desafio`, `/plano`) roda **só no notebook 1**. O notebook 2 lê o resultado no
repositório (`docs/DECISAO.md`, `docs/PLANO.md`).

## Onde ficam os pesos (recalibrar se a régua for publicada)

- **Nota das ideias:** bloco `PESOS` em `.claude/commands/desafio.md` (dor 25%, encaixe com a dor do usuário 10%,
  encaixe com o objetivo do patrocinador 10%, familiar + criativo 20%, originalidade 15%, viabilidade 10%, negócio
  10%). Pelo menos uma das 3 finalistas ataca o objetivo do patrocinador.
- **Tempo do pitch e ênfase:** bloco `PESOS` em `.claude/commands/pitch.md`.
- **Nota do jurado:** dois blocos em `.claude/agents/jurado-cetico.md`: `RÉGUA-TRIAGEM` (o que foi construído,
  execução técnica 35%) e `RÉGUA-IDEIAS-E-PITCH` (ideias no `/desafio` e o pitch).

Como recalibrar: troque os pesos pelos critérios oficiais (mesmos nomes e proporções da régua), mantendo a soma em
100%. Um critério oficial que não existe aqui (ex.: "impacto social") entra como linha nova; um daqui que a régua não
tem cai para 5% ou sai. Faça isso no kit **e** no projeto do dia (o `/montar` copia a pasta `.claude/`).

## Comandos e subagentes

| Comando | Quando e onde | O que faz |
|---|---|---|
| `/iniciar` | o dia todo, notebook 1 | O condutor: lê o estado e a hora, executa só a próxima fase (seguindo os comandos abaixo) e diz o próximo passo |
| `/status` | quando quiser, qualquer notebook | Onde estamos e o próximo passo, em 5 linhas; só lê |
| `/desafio` | 9h20, notebook 1 | Decodifica o desafio (único ou por trilha), gera 40 ideias, filtra, dá nota, chama o jurado cético e entrega 3 finalistas (num enunciado fechado: requisitos, ambiguidades, testes e diferencial). **Para.** |
| `/montar` | 10h, notebook 1 | Cria o repositório do dia ao lado do kit e sobe a base na Vercel (~15 min) |
| `/plano` | ~10h15, notebook 1 | Tarefas de A, B e C (a do C sem computador), branches, ordem de merge, fluxo mínimo e gatilhos de plano B |
| `/triagem` | ~13h, notebook 1 | Execução técnica visível, README de triagem e técnico, app abrindo no momento de impacto, roteiro do vídeo |
| `/checar-demo` | ~13h, notebook 2 | Percorre a demo em 375/1440 px, claro/escuro e com a IA fora do ar |
| `/pitch` | 13h30, notebook 1, com o C | Roteiro de 5 min (com e sem slides), respostas para o júri e plano se a demo falhar; ensaios às 14h |

**O condutor:** no dia, o notebook 1 só roda **`/iniciar`**, repetidamente: ele lê o estado (`ESTADO.md`,
`DECISOES.md`, `DESAFIO.md`, em `notas/` e depois em `docs/` do projeto), executa só a próxima fase seguindo os
comandos acima e diz o próximo passo. O notebook 2 usa **`/status`** (só lê). Travou: conversa nova e `/iniciar`. Se
o condutor falhar, os comandos acima seguem funcionando à mão (PLANO MANUAL, no `docs/CHECKLIST-DIA.md`).

**Modelo:** o mais forte no `/desafio` e no `/pitch`; o mais rápido no resto (troque com `/model`).

Subagentes em `.claude/agents/`: `jurado-cetico` (avaliador independente), `interface` (telas no padrão do Teto) e
`dados-ia` (cadeia de IA, extração com schema, modo demo, dados fictícios).
