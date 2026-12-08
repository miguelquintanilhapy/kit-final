---
description: Às 13h30, no projeto do dia. Roteiro de 5 min, respostas curtas para o júri, versão para telão e plano se a demo ao vivo falhar.
---

# /pitch: 5 minutos que decidem

Leia `docs/DECISAO.md` (manchete, demo de 30 s, momento de impacto, negócio, pesquisa dos jurados),
`docs/PLANO.md` (o que ficou pronto e o que foi cortado), o `README.md` e o código só o necessário para a frase
técnica. Escreva tudo em `docs/PITCH.md`, a partir do modelo `../kit-final/docs/modelos/roteiro-pitch.md`.

Regras de conteúdo:

- **Só diga o que funciona e o que foi medido.** Nada de número inventado: tamanho de mercado e preço vêm com a
  fonte ou com "estimativa nossa". As porcentagens das simulações do kit **não** entram no pitch.
- Fale como quem apresenta: frases curtas, palavras do enunciado (as palavras-chave do `/desafio`), nenhum jargão sem
  explicação.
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
que aparece na tela. Marque onde quem apresenta passa a palavra ou o clique, se forem duas pessoas.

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

## 3. Versão para telão

- No máximo **6 slides** (se o regulamento permitir slides), uma ideia cada, **no máximo 6 palavras**, fonte grande
  (40 pt ou mais), alto contraste, o nome e o link no último. A demo é o próprio app, não um print.
- O app no telão: zoom do navegador em 125–150%, tema que contrasta melhor na sala (confirmar na sala, se puder),
  abas e notificações fechadas, dados fictícios, a demonstração recomeçada antes de subir.
- Monte no Google Slides ou no que o time tiver; se o regulamento pedir só a demo, pule os slides.

## 4. Se a demo ao vivo falhar

- **Gatilho:** a tela não responde em 10 s, ou aparece erro. Não depure no palco.
- **Frase de transição** pronta (ex.: "A rede daqui não colaborou; aqui está a mesma demo gravada às 13h30").
- O **vídeo de reserva** (`docs/VIDEO.md`) aberto numa aba, pronto para dar play, no notebook do pitch e num link.
- Plano C: prints do fluxo na ordem, em `public/prints/`.

## 5. Ensaios e jurado

- Chame o subagente **`jurado-cetico`** em **modo pitch** com o `docs/PITCH.md` (sem dizer o que o time acha). Traga a
  nota, as 3 perguntas mais difíceis que ele faria e o que cortar.
- Proponha **dois ensaios cronometrados** antes das 14h. Depois de cada um, o time diz o tempo real de cada parte;
  ajuste o roteiro para caber em 4:45.
- Termine com o roteiro final em `docs/PITCH.md` e a frase: **"Ensaiem de novo, com o cronômetro."**
