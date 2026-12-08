---
description: Às ~13h, no projeto do dia. Prepara o projeto para a triagem do Top 10: README, app abrindo no momento de impacto e roteiro do vídeo de 1 min.
---

# /triagem: passar na peneira dos 30 segundos

Base: seção 6 do briefing (`../kit-final/docs/BRIEFING.md`). São ~65 projetos olhados em poucos minutos cada. Em
**30 segundos** quem abrir o projeto precisa entender **a dor, a solução e ver o app funcionando**. Leia
`docs/DECISAO.md` e `docs/PLANO.md` antes.

## 1. README de entrega

Reescreva o `README.md` a partir do modelo `../kit-final/docs/modelos/README-projeto.md` (se o kit não estiver ao
lado, use a estrutura abaixo). Regras:

- **1ª linha (o título e a frase logo abaixo): a manchete** com a dor e a solução, a mesma do pitch.
- Logo depois: **link do app no ar** (domínio de produção, testado numa janela anônima agora) e **um print ou GIF**
  do momento de impacto, em `public/prints/` (o papel 3 tira; dados fictícios).
- **"Teste em 30 segundos":** 3 passos numerados, do link ao momento de impacto, com o que o avaliador vai ver.
- **Como funciona, em 3 linhas:** a arquitetura em linguagem simples ("A IA só lê o documento; quem decide é código
  testado; se a IA cai, o app segue com respostas gravadas").
- Depois disso (quem quiser se aprofundar): o que faz, como rodar localmente, estrutura, testes, limitações
  declaradas como escolha de escopo, equipe.
- Nada de chave, nada de dado real, nada de "TODO". Links relativos funcionando.
- Se a entrega pedir outro formato (formulário, slides), adapte o mesmo conteúdo, na mesma ordem.

**Pronto quando:** alguém do time que não escreveu o README o lê por 30 s, fecha e consegue dizer a dor, a solução e
onde clicar.

## 2. O app abre direto no momento de impacto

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

## 3. Roteiro do vídeo de ~1 min

Escreva `docs/VIDEO.md` com o roteiro para gravar a tela (o papel 3 grava às 13h30; ele é também o vídeo de reserva
do pitch):

| Tempo | Tela | Fala (curta) |
|---|---|---|
| 0–10 s | A dor (uma frase na tela ou a pessoa no momento da dor) | A manchete |
| 10–40 s | O fluxo da demo, até o momento de impacto | O que o usuário faz e o que o app responde |
| 40–50 s | Como funciona, em uma imagem (rastro da IA, teste, regra) | "A IA só propõe; o código decide" |
| 50–60 s | O link e o nome | Fechamento |

Instruções de gravação: resolução 1920×1080 ou 1280×720, zoom do navegador em 125–150% para leitura no telão,
cursor visível, nenhuma aba, notificação ou favorito com dado pessoal na tela, dados fictícios, áudio limpo (ou
legenda). Gravar duas vezes e ficar com a melhor. Guardar o arquivo no notebook **e** num link (Drive ou YouTube não
listado), caso a entrega peça.

## 4. Conferir com o jurado

Chame o subagente **`jurado-cetico`** em **modo triagem**, passando só o link do repositório (ou o `README.md`) e o
link do app. Traga a nota e o que ele mudaria, e aplique o que couber até as 13h30.
