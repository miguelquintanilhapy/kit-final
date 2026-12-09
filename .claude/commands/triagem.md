---
description: Às ~13h, no projeto do dia (ou no ../teto, no modo Teto). Prepara o que foi construído para a primeira peneira: execução técnica visível, README de triagem e técnico, app abrindo no momento de impacto e roteiro do vídeo de 1 min.
---

# /triagem: passar na primeira peneira

A final é um **desafio de programação**: até as 14h, o que provavelmente se avalia é **o que foi construído**. Pesa
mais a **execução técnica visível**: funciona ponta a ponta no link público, código organizado, testes passando, CI
verde, README técnico claro. E continua valendo a regra dos 30 segundos da seção 6 do briefing
(`../kit-final/docs/BRIEFING.md`): quem abrir o projeto entende a dor, a solução e vê o app funcionando.

**Tipo especificação?** Se o `docs/DECISAO.md` diz `Tipo: especificação`, siga também a seção "Tipo
especificação" no fim deste arquivo: o README ganha a tabela requisito → como foi atendido → teste.

**Modo Teto?** Se a pasta atual é o `teto` (existe `docs/final/DECISAO.md`), siga também a seção "Modo Teto" no fim
deste arquivo: ela muda o que conferir, o README e o vídeo.

Leia `docs/DECISAO.md` e `docs/PLANO.md` antes (no modo Teto, `docs/final/DECISAO.md` e `docs/final/PLANO.md`). **Nada aqui é funcionalidade nova:** é deixar visível e sólido o que
já existe. Nenhuma mudança que arrisque quebrar o fluxo da demo.

## 1. Execução técnica visível (primeiro, porque pesa mais)

Rode e mostre a saída de cada item; o que falhar vira tarefa curta, com dono (código: A; telas: B).
Os comandos funcionam no PowerShell 7 e no Git Bash. O `git grep` devolve nada (código 1) quando está tudo certo:

- [ ] `npm run check` verde (lint, tipos, testes), sem aviso de lint.
- [ ] `npm run build` verde, e a CI do último commit da `main` verde (`gh run list --limit 1`).
- [ ] **Fluxo ponta a ponta no link público**, numa janela anônima: do estado inicial ao momento de impacto, sem erro
      no console.
- [ ] **Testes que contam:** a regra de negócio do núcleo tem testes com os casos de borda (zero, limite exato,
      acima do limite) e a validação da IA tem testes com provedores falsos. Conte os testes (o número vai no README;
      o Vitest mostra o total no fim do `npm test`).
- [ ] **Código organizado:** regra de negócio só em `src/core` (nenhuma conta de negócio em tela ou rota); núcleo sem
      `import` de fora (`git grep -nE 'from .(@/(server|lib|app|components)|next|react|node:)' -- src/core` vazio);
      sem cor solta (`git grep -nE '#[0-9a-fA-F]{3,8}[^0-9a-zA-Z]|rgba?\(' -- 'src/*.tsx'` vazio).
- [ ] **Sem lixo:** nada de `console.log` nem `TODO` (`git grep -nE 'console\.log|TODO' -- src` vazio), código
      comentado, arquivos de exemplo do create-next-app (`git ls-files public` não lista `next.svg`, `vercel.svg`,
      `file.svg`, `globe.svg`, `window.svg`, a não ser que sejam usados), pastas vazias, scripts temporários
      (`scripts/checar-demo.mjs`, `tmp/`).
- [ ] **Sem segredo:** `git log --oneline -E -G 'AIza|sk-or-|sb_secret_|eyJhbGci'` não mostra nenhum commit (são os
      começos das chaves do Google, do OpenRouter e do Supabase); o `.env.example` só tem nomes; a CI do gitleaks
      está verde.
- [ ] **Histórico:** `git shortlog -sne` mostra commits de **todos os integrantes**, cada um com o próprio nome;
      mensagens `feat:`/`fix:`/`docs:` claras.

## 2. README de entrega (de triagem e técnico)

Reescreva o `README.md` a partir do modelo `../kit-final/docs/modelos/README-projeto.md` (se o kit não estiver ao
lado, use a estrutura abaixo). Ordem e regras:

1. **Título e a frase logo abaixo: a manchete** com a dor e a solução, a mesma do pitch.
2. **Link do app no ar** (domínio de produção, testado numa janela anônima agora), **selo da CI** e **um print ou
   GIF** do momento de impacto, em `public/prints/` (dados fictícios).
3. **"Teste em 30 segundos":** 3 passos numerados, do link ao momento de impacto, com o que o avaliador vai ver.
4. **"Execução técnica"**, logo em seguida, curta e verificável:
   - arquitetura em 3 a 5 linhas (as camadas e a regra "a IA só propõe; o código decide"), de preferência com um
     diagrama pequeno (Mermaid);
   - **qualidade:** número de testes, o que testam, `npm run check`, CI;
   - **decisões técnicas** (3 a 5 linhas, cada uma com o porquê: centavos inteiros, núcleo puro, cadeia de IA com
     fallback, modo demo);
   - como rodar localmente e como rodar os testes (comandos que funcionam num clone novo, sem chave: modo demo).
5. Depois: o que faz, estrutura de pastas, escolhas de escopo (limitações como escolha consciente, com o próximo
   passo), tecnologias usadas (cite o Gemini se ele é usado de verdade), equipe.

Regras: nada de chave, nada de dado real, nada de "TODO". Links relativos funcionando. Se a entrega pedir outro
formato (formulário, slides), adapte o mesmo conteúdo, na mesma ordem.

**Pronto quando:** (a) alguém do time que não escreveu o README o lê por 30 s, fecha e consegue dizer a dor, a solução
e onde clicar; (b) os comandos de "como rodar" e "como testar", copiados do README num clone novo, funcionam.

## 3. O app abre direto no momento de impacto

- A rota `/` mostra, **sem nenhum clique**, a tela do momento de impacto (ou a um toque dele), com dados fictícios
  realistas já carregados. Sem login, sem tela de boas-vindas que bloqueia, sem tela vazia.
- Se o fluxo precisa de uma ação para chegar ao impacto, deixe essa ação como o botão mais visível da tela, com
  texto que diz o que acontece ("Enviar nota de exemplo").
- Ofereça um "Recomeçar demonstração" (ou similar) que volta ao estado inicial, para o próximo avaliador não pegar
  o estado do anterior.
- O selo "Demonstração · dados fictícios" visível, discreto.
- Título da aba do navegador e prévia de link (Open Graph: título, descrição e imagem) com a manchete.

**Pronto quando:** numa janela anônima, em 375 px e em 1440 px, o link abre no impacto em menos de 3 s, sem erro no
console.

## 4. Roteiro do vídeo de ~1 min

Escreva `docs/VIDEO.md` com o roteiro para gravar a tela (o C grava às 13h30, no celular; ele é também o vídeo de reserva
do pitch). Se a entrega pedir vídeo com outra duração, siga o regulamento.

| Tempo | Tela | Fala (curta) |
|---|---|---|
| 0–10 s | A dor (uma frase na tela ou a pessoa no momento da dor) | A manchete |
| 10–40 s | O fluxo da demo, até o momento de impacto | O que o usuário faz e o que o app responde |
| 40–55 s | Como funciona: o rastro da IA, os testes passando, a regra no núcleo | "A IA só propõe; o código decide" e a prova |
| 55–60 s | O link e o nome | Fechamento |

Instruções de gravação (diga qual das duas usar, pela tela em que a demo fica melhor):

- **No celular do C** (o app é mobile-first): gravação de tela nativa do celular, no link público, com "Não
  perturbe" ligado e o microfone, se a fala for gravada junto.
- **No notebook 1** (se a demo é melhor no computador): gravação de tela do Windows (`Win+Alt+R`, Xbox Game Bar),
  1920×1080 ou 1280×720, zoom do navegador em 125–150%, cursor visível, com o C narrando ao lado.

Nos dois casos: nenhuma aba, notificação ou favorito com dado pessoal na tela, dados fictícios, áudio limpo (ou
legenda). Gravar duas vezes e ficar com a melhor. Guardar o arquivo no celular do C, no notebook 1 (para o palco)
**e** num link (Drive ou YouTube não listado), caso a entrega peça.

## 5. Conferir com o jurado

Chame o subagente **`jurado-cetico`** em **modo triagem**, passando o caminho do projeto (para ele ler o código e
rodar o `check`), o `README.md` e o link do app. Traga a nota por critério e as 3 mudanças, e aplique até as 13h30 só
as que não arriscam o fluxo da demo.

## Modo Teto (a final pediu para evoluir o Teto)

Rode no notebook 1, dentro do `..\teto`, na branch do dia. O que se avalia é **o que a final acrescentou** ao Teto, e
que nada do que já funcionava quebrou. A regra principal é o `AGENTS.md` do Teto. A tag `final-antes` (do `/montar`)
marca o ponto de partida.

**Ensaio ou dia da final?** Antes de qualquer `git push`, `gh pr` ou tag enviada, rode `git remote -v`. Se não
mostrar nada, esta pasta é a **cópia de ensaio** do `/montar` (parte T, "Modo ensaio"): faça tudo localmente e, no
lugar de push, pull request e merge, só escreva os comandos que rodariam no dia. Se mostrar o `origin` do Teto e
hoje não for 12/12/2026, ou se o `docs\final\DECISAO.md` não tiver a linha `Liberação do Teto: sim`, **pare**: o
repositório real só é usado no dia da final, depois da liberação confirmada.

**1. Execução técnica: o que conferir, no lugar da lista da seção 1** (mostre a saída de cada um):

- [ ] `npm run check` verde, e o **número de testes** comparado com o de antes (anotado no `/montar`, etapa T4): a
  final acrescentou testes para a regra nova?
- [ ] O eval como a CI roda: `npm run eval -- --no-write --min-correct 0.75 --max-silent-wrong 0.10`.
- [ ] `npm run build` termina (várias telas do Teto são pré-renderizadas).
- [ ] A CI verde no pull request e na `main`: `gh pr checks <numero>` e `gh run list --branch main --limit 1`.
- [ ] O que mudou na final, por pasta: `git diff --stat final-antes..HEAD`. Regra de negócio nova está em
  `src/core`, com teste ao lado?
- [ ] O fluxo antigo continua funcionando no link de produção (nota → conferir → painel, com uma nota já enviada,
  para não gastar cota) e a funcionalidade nova também.
- [ ] O `docs/EVAL-RESULTS.md` não mudou sem querer: `git diff --stat final-antes..HEAD -- docs/EVAL-RESULTS.md` não
  mostra nada (a não ser que o eval tenha sido regravado de propósito).
- [ ] Prompt: `git diff --stat final-antes..HEAD -- src/server/extraction/prompt.ts`. Se mudou, o `PROMPT_VERSION`
  subiu e as gravações do eval foram refeitas.
- [ ] Banco: `git diff --stat final-antes..HEAD -- supabase/migrations`. Se há migração nova, ela foi aplicada pelo
  dono do banco e o `docs/DATA-MODEL.md` foi atualizado.
- [ ] Docs que a mudança afeta atualizados (`AGENTS.md` do Teto: README, `docs/ARCHITECTURE.md`,
  `docs/INTERFACE.md`, `docs/AI-ENGINEERING.md`, `docs/DATA-MODEL.md`).
- [ ] Lixo e segredos no que a final acrescentou: `git log --oneline -E -G 'console\.log|TODO' final-antes..HEAD -- src`
  e `git log --oneline -E -G 'AIza|sk-or-|sb_secret_|eyJhbGci' final-antes..HEAD` não mostram nada.
- [ ] Commits da final dos três, cada um com o próprio nome: `git shortlog -sne final-antes..HEAD`.

**2. README do Teto, no lugar do modelo de README** (não reescreva o README inteiro; o do Teto já é bom):

- Logo abaixo do título e da manchete, uma seção nova **"Na final do Hack Brasil (12/12/2026)"**, nesta ordem:
  1. O desafio, em uma frase, e a resposta do Teto, em uma frase.
  2. **Antes e depois:** dois prints lado a lado (o do C, das 10h, e o da tela nova), em `docs/final/`.
  3. **Teste em 30 segundos:** o link de produção direto na tela nova e os 3 passos até o momento de impacto.
  4. **O que mudou por dentro:** os módulos que mudaram, a regra nova no núcleo, os testes (de N para M), a CI.
  5. Limitações da funcionalidade nova, como escolha de escopo.
- Atualize as seções que a mudança afeta: "O que faz", "Estado atual" e "Limitações conhecidas".

**3. A demo mostra o antes e o depois:** o link do README abre direto na tela da funcionalidade nova (rota própria
ou parâmetro), não no Painel. Se o momento de impacto depende de dado, o dado fictício já está no banco.

**4. Vídeo (no lugar da tabela da seção 4):**

| Tempo | Tela | Fala (curta) |
|---|---|---|
| 0–10 s | A dor | A manchete |
| 10–20 s | **Antes:** o Teto da fase 1, onde a dor continuava (o print das 10h ou a tela atual) | "O Teto já fazia X, mas não Y" |
| 20–45 s | **Depois:** a funcionalidade nova até o momento de impacto | O que o usuário faz e o que o app responde |
| 45–55 s | Por dentro: a regra no núcleo, os testes passando, a CI e o eval verdes | "A IA só propõe; o código decide" |
| 55–60 s | O link e o nome | Fechamento |

**5. Jurado:** passe ao `jurado-cetico` (modo triagem) também a tag `final-antes`, pedindo que julgue **o que mudou
desde ela** (`git diff final-antes..HEAD`) e se algo do que já existia piorou.

## Tipo especificação (o enunciado já dizia o que construir)

O avaliador vai conferir requisito por requisito. A execução técnica visível, aqui, é **mostrar que cada requisito
foi atendido e provado por um teste**.

**1. Conferir, a mais (mostre a saída):**

- [ ] Todo requisito de `docs/REQUISITOS.md` tem teste com o ID no nome. Liste os testes com
  `git grep -nE 'R[0-9]+:' -- '*.test.ts'` e compare com a tabela: requisito sem teste é a primeira coisa a resolver.
- [ ] `npm run check` verde, e cada teste `R<n>` passando (no Vitest, `npx vitest run -t "R3:"` roda só o do R3).
- [ ] Se há testes automáticos oficiais, rode-os e anote o placar ("18 de 20"); os que falham viram tarefa curta, com
  dono, se couberem até 13h30.
- [ ] Os requisitos **de forma** (nomes de rota e de campo, formato, código de status, porta) conferidos contra o
  enunciado, um por um, no link público.
- [ ] As suposições provisórias (ambiguidades que os organizadores não responderam) estão escritas no README.

**2. README: a tabela de requisitos**, logo depois de "Teste em 30 segundos" (antes da "Execução técnica"):

```markdown
## Requisitos do desafio

| ID | Requisito | Como foi atendido | Teste | Status |
|---|---|---|---|---|
| R1 | <requisito, nas palavras do enunciado> | <o que o sistema faz, e onde: `src/core/x.ts`, rota `POST /api/y`> | [`src/core/x.test.ts`](src/core/x.test.ts), "R1: ..." | ✅ atendido |
| R2 | ... | ... | ... | 🟡 parcial: <o que falta> |

**Suposições** (o enunciado admitia duas leituras e não houve resposta a tempo): <ambiguidade> → <o que
assumimos e por quê>.
```

- Status com ícone **e** texto (✅ atendido, 🟡 parcial, ❌ não atendido), nunca só a cor; o que não foi atendido
  aparece com a razão, como escolha de escopo.
- Uma linha de resumo antes da tabela: "**12 de 12 requisitos obrigatórios atendidos**, 3 de 5 desejáveis; todos
  com teste automatizado."
- Se houver testes oficiais, o placar e o comando para rodá-los.
- O diferencial vem **depois** da tabela, com o momento de impacto.

**3. Vídeo:** entre 10 e 40 s, mostre o fluxo que atende aos requisitos principais; entre 40 e 55 s, a tabela de
requisitos e os testes passando (`npm test` com os nomes `R<n>`); o diferencial só se sobrar tempo.

**4. Jurado:** passe ao `jurado-cetico` o enunciado e o `docs/REQUISITOS.md`, pedindo que confira, requisito por
requisito, se o atendimento e o teste batem com o que o enunciado pede.

