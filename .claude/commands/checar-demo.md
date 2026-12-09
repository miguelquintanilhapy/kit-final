---
description: Às ~13h, no projeto do dia. Percorre o fluxo da demo em 375 e 1440 px, temas claro e escuro, e com a IA fora do ar, listando o que quebra ou confunde.
argument-hint: "[link do app; padrão: o domínio de produção anotado em docs/DECISAO.md]"
---

# /checar-demo: achar o que quebra antes do júri

Leia o roteiro da demo de 30 s em `docs/DECISAO.md` e o fluxo principal em `docs/PLANO.md`. O alvo é o **link
público** (`$ARGUMENTS` ou o anotado em `docs/DECISAO.md`); se ele ainda não tiver o último commit, confira também
`npm run build && npm start` local.

**Quem roda é o B, no notebook 2**, na branch dele atualizada com a `main` (`git fetch origin` e
`git merge origin/main`); o notebook 1 fica livre para o `/triagem`. O C confere no celular dele a linha 1 da matriz
abaixo (o celular de verdade pega o que a emulação não pega).

**Modo Teto** (a pasta é o `teto`, com `docs/final/`): leia `docs/final/DECISAO.md` e `docs/final/PLANO.md`;
acrescente à matriz uma linha **"fluxo antigo"** (enviar uma nota **já enviada** → conferir → Painel, que não gasta
cota) para provar que nada quebrou; e, para "IA fora do ar", não há `DEMO_MODE` no Teto: confira o lançamento sem
nota e a mensagem de quando a leitura falha. Não gaste a cota do dia.

**Não corrija nada durante a checagem.** Primeiro a lista completa; depois o time decide o que corrigir.

## Como navegar

Use a ferramenta de navegador que esta sessão tiver (extensão do Chrome, Playwright MCP ou similar). Se não houver
nenhuma, escreva um script temporário com Playwright em `scripts/checar-demo.mjs` (fora do app; pode ser apagado
depois) que abre o link, executa os passos do roteiro e tira capturas em `tmp/checagem/` (adicione `tmp/` ao
`.gitignore`: `Add-Content .gitignore 'tmp/'`). Instale o pacote sem mexer no `package.json`
(`npm i --no-save playwright`) e rode com `node scripts/checar-demo.mjs`. Se o Chromium do Playwright não estiver
instalado: `npx playwright install chromium` (leva alguns minutos; melhor ter feito na véspera).

## A matriz

Percorra o roteiro **inteiro** em cada combinação, tirando uma captura do momento de impacto em cada uma:

| # | Largura | Tema | IA |
|---|---|---|---|
| 1 | 375 × 812 | claro | normal |
| 2 | 375 × 812 | escuro | normal |
| 3 | 1440 × 900 | claro | normal |
| 4 | 1440 × 900 | escuro | normal |
| 5 | 375 × 812 | (qualquer) | **fora do ar** |
| 6 | 1280 × 720, zoom 150% | o do telão | normal |

- Tema: emule `prefers-color-scheme` (Playwright: `colorScheme: "dark"`), ou use o seletor de tema do app se houver.
- **IA fora do ar:** rode local em modo demo (PowerShell 7: `$env:DEMO_MODE = "1"`, depois
  `npm run build && npm start`, e no fim `Remove-Item Env:DEMO_MODE`) e confirme que a demo
  segue com as respostas gravadas ou cai no formulário manual com texto que diz o que fazer. Se o app tiver um jeito
  de forçar isso no link público (variável na Vercel), **não mude a produção sem o A autorizar**.
- A linha 6 simula o telão: texto legível de longe, nada cortado.

## O que procurar em cada tela

- Quebra: erro no console, tela branca, 404, carregando infinito, layout estourado, texto cortado, rolagem lateral.
- Confusão: botão principal que não é o mais visível, texto em inglês ou genérico ("inválido", "erro"), número sem
  unidade, estado de risco só em cor (sem ícone e texto), cor solta que some num dos temas, contraste baixo.
- Tela vazia ou sem saída: todo estado vazio diz o que fazer; todo erro tem um botão de saída.
- Demo: quantos toques até o momento de impacto? Ele aparece em menos de 30 s? Dá para recomeçar a demonstração?
- Dados: algum dado parece real (nome de pessoa conhecida, documento sem cara de fictício)? Algum "R$ 100,00"
  redondo demais ou "Fulano"?
- Velocidade: quanto leva a primeira tela e a resposta da IA (anote os segundos).

## Saída

Uma lista única, ordenada por gravidade:

1. **Quebra a demo** (corrigir antes das 13h30).
2. **Confunde o júri** (corrigir se for rápido).
3. **Polimento** (só se sobrar tempo; senão, nunca).

Cada item: onde (tela, combinação da matriz), o que acontece, a captura, e a correção sugerida em uma linha com o
papel responsável. Termine com: **"Quais destes vamos corrigir até as 13h30?"** e **pare** esperando o time.
