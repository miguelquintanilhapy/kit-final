---
description: Às 13h30, no projeto do dia. Roteiro de 5 min (com e sem slides, para uma ou duas pessoas), respostas curtas para o júri e plano se a demo ao vivo falhar. Ensaios das 14h às 15h.
---

# /pitch: 5 minutos que decidem

Os times que mais se destacarem no desafio de programação são convidados a apresentar no palco às 15h. **Quando
rodar:** o roteiro às 13h30, junto com o vídeo de reserva (o código já está congelado); os **ensaios das 14h às 15h**,
depois da entrega, sem mexer no código. O pitch não rouba tempo da execução técnica, que é o que leva ao palco.

Leia `docs/DECISAO.md` (manchete, demo de 30 s, momento de impacto, negócio), `docs/DECISOES.md` (o registro das
decisões do dia, se existir), a pesquisa dos jurados em `../kit-final/notas/jurados.md` (fora do git: não copie nada
dela para o repositório),
`docs/PLANO.md` (o que ficou pronto e o que foi cortado), o `README.md` e o código só o necessário para a frase
técnica. Escreva tudo em `docs/PITCH.md`, a partir do modelo `../kit-final/docs/modelos/roteiro-pitch.md`.

**Modo Teto** (a pasta é o `teto`, com `docs/final/`): os arquivos são `docs/final/DECISAO.md`,
`docs/final/PLANO.md` e `docs/final/PITCH.md`. O pitch conta **o antes e o depois** sem virar pitch da fase 1: no
máximo 15 s sobre o que o Teto já fazia ("O Teto já mostrava quanto falta para o limite; faltava X"), e o resto é a
funcionalidade da final, com a demo terminando no momento de impacto dela. Na parte "Como funciona", vale citar o que
o Teto já tinha de sólido (testes, eval na CI) como base para a mudança de hoje.

**Tipo especificação** (o `docs/DECISAO.md` diz `Tipo: especificação`): o júri já conhece o enunciado, então a dor
encolhe (até 20 s) e o pitch prova cumprimento: "**X de Y requisitos atendidos, cada um com teste automatizado**"
(e o placar dos testes oficiais, se houver), a demo percorrendo os requisitos principais e terminando no
**diferencial**. As suposições sobre ambiguidades entram nas respostas para o júri, não no roteiro.

Regras de conteúdo:

- **Só diga o que funciona e o que foi medido.** Nada de número inventado: tamanho de mercado e preço vêm com a
  fonte ou com "estimativa nossa". As porcentagens das simulações do kit **não** entram no pitch.
- Fale como quem apresenta: frases curtas, palavras do enunciado (as palavras-chave do `/desafio`), nenhum jargão sem
  explicação.
- **Tecnologia Google (o Google apoia o evento):** se o Gemini (ou outra tecnologia Google) é usado **de verdade**
  no que foi entregue, cite pelo nome na parte "Como funciona" ("o Gemini lê a nota; o nosso código decide"). Confira
  antes no rastro da IA ou no `MODEL_CHAIN` da Vercel: se a demo roda com resposta gravada ou caiu para outro
  provedor, diga o que é verdade ("usamos o Gemini; para a demo não depender da rede, gravamos as respostas"). Nunca
  cite tecnologia que não foi usada.
- **Limitações não abrem o pitch.** Se perguntarem, admita com honestidade e apresente como escolha consciente de
  escopo ("escolhemos fazer X impecável em 4 horas; Y é o próximo passo").

## 1. Roteiro de 5 minutos

<!-- PESOS: tempo de cada parte. Recalibre se a régua oficial for publicada (ex.: se "viabilidade de negócio"
valer muito, aumente "Negócio e próximo passo"). A soma tem que dar 5:00, com ~15 s de folga. -->

| Parte | Tempo | O que entra |
|---|---|---|
| Dor | 0:00–0:40 | A história de **uma pessoa** (fictícia, mas concreta: nome, situação, o momento em que dói) e o custo da dor |
| Solução em 1 frase | 0:40–0:55 | A manchete |
| Demo ao vivo | 0:55–2:45 | O roteiro de 30 s, mais devagar e narrado, terminando no **momento de impacto**; pausa de 2 s nele |
| Como funciona | 2:45–3:15 | **Uma** frase técnica: "A IA só propõe; o código decide", e a prova (teste, validação, fallback) |
| Negócio e próximo passo | 3:15–4:15 | Quem paga, quanto, por que continua depois do evento; o próximo passo concreto |
| Fechamento | 4:15–4:45 | Volta à pessoa da abertura, agora com a solução; a manchete de novo |

<!-- fim dos PESOS -->

Escreva a fala completa de cada parte (o que se diz, palavra por palavra, no tom de quem apresenta) e, ao lado, o
que aparece na tela **nas duas versões** (com slides e só com o app; ver a seção 3). Marque onde a palavra ou o
clique passa, para o caso de serem duas pessoas.

## 2. Respostas curtas para o júri (até 20 s cada)

Prepare uma resposta de 2 ou 3 frases, específica do projeto, para:

- **Modelo de negócio:** quem paga, quanto, e por quê.
- **Concorrentes:** quem já faz algo parecido (pesquise, se houver busca) e a diferença em uma frase.
- **"E se a IA errar?":** a IA só propõe; o que o código valida; o usuário confere; o que acontece quando a IA cai
  (fallback, modo demo, formulário).
- **Tamanho do mercado:** um número com fonte (ex.: dado público oficial), ou "estimativa nossa, a partir de X".
- **Privacidade e LGPD:** que dado o app trata, onde fica, o que não guarda, dados fictícios na demo, o que falta
  para produção.
- **"Por que não uma planilha?":** o que o app faz que a planilha não faz no momento da dor (o momento de impacto).
- **O que vem depois:** os próximos 30 dias, concretos.
- Mais 2 perguntas prováveis dos jurados pesquisados (se houver pesquisa no `docs/DECISAO.md`).
- **Limitações:** a lista honesta do que não está pronto, cada uma com a frase de escolha de escopo.

## 3. Com e sem slides, uma ou duas pessoas

Ainda não sabemos se a final permite slides, quantas pessoas podem falar nem se há perguntas (ver
`docs/BRIEFING.md`, seção 11). Por isso o `docs/PITCH.md` sai com **as duas versões prontas**; o time ensaia as duas e
usa a que o regulamento (ou o organizador no palco) permitir.

- **A fala é a mesma** nas duas versões. Só muda o que aparece na tela; assim ninguém decora dois textos.
- **Com slides:** no máximo **6 slides**, uma ideia cada, **no máximo 6 palavras**, fonte grande (40 pt ou mais), alto
  contraste, o nome e o link no último. A demo é o próprio app, não um print: o slide 3 é "trocar para o navegador".
  Monte no Google Slides (ou no que o time tiver) e deixe também um **PDF** no notebook e no celular, para o caso de o
  notebook do palco não ser o nosso.
- **Sem slides (só o app):** a tela mostra o app o tempo todo. A dor e a manchete são ditas com o app numa tela
  "limpa" (a inicial, com dados fictícios); o "Como funciona" usa o rastro da IA, se o app mostra, ou só a fala; o
  fechamento termina no momento de impacto, parado na tela, com o link no rodapé ou no README aberto em outra aba.
  Escreva, para cada parte, **qual tela do app** fica no telão.
- **Uma pessoa:** quem apresenta fala e clica. Ensaie os cliques: nada de procurar botão no palco.
- **Duas pessoas:** uma fala, a outra clica a demo (e assume o vídeo de reserva se a demo falhar). Marque no roteiro
  a frase exata em que a palavra passa e combine um sinal (um aceno) para "pode clicar". As respostas ao júri ficam
  com quem melhor conhece cada assunto: produto e negócio com quem apresenta; técnica com o A.
- **Se houver perguntas:** as respostas curtas da seção 2. **Se não houver:** a resposta mais forte ("E se a IA
  errar?" ou "Por que não uma planilha?") vira uma frase dentro do "Como funciona".
- **O app no telão:** zoom do navegador em 125–150%, tema que contrasta melhor na sala (confirmar na sala, se puder),
  abas e notificações fechadas, dados fictícios, a demonstração recomeçada antes de subir.

## 4. Se a demo ao vivo falhar

- **Gatilho:** a tela não responde em 10 s, ou aparece erro. Não depure no palco.
- **Frase de transição** pronta (ex.: "A rede daqui não colaborou; aqui está a mesma demo gravada às 13h30").
- O **vídeo de reserva** (`docs/VIDEO.md`) aberto numa aba, pronto para dar play, no notebook que vai ao palco, no celular do C e num link.
- Plano C: prints do fluxo na ordem, em `public/prints/`.

## 5. Ensaios e jurado

- Chame o subagente **`jurado-cetico`** em **modo pitch** com o `docs/PITCH.md` (sem dizer o que o time acha). Traga a
  nota, as 3 perguntas mais difíceis que ele faria e o que cortar.
- Proponha **dois ensaios cronometrados** entre 14h e 15h (de preferência um antes do anúncio das 14h40 e outro
  depois, já sabendo se vamos ao palco). Se a regra dos slides ainda não estiver clara, o primeiro ensaio é com
  slides e o segundo só com o app. Depois de cada um, o time diz o tempo real de cada parte;
  ajuste o roteiro para caber em 4:45.
- Termine com o roteiro final em `docs/PITCH.md` e a frase: **"Ensaiem de novo, com o cronômetro."**
