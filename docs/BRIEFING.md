# Briefing: tudo o que foi decidido para a final

Este arquivo resume a pesquisa e as decisões tomadas antes de montar o kit. Quem for montar ou ajustar o kit
lê isto primeiro. Ele explica o **porquê** de cada regra.

## 1. A final

- **Quando e onde:** sábado, 12/12/2026, na FMUSP (Av. Dr. Arnaldo, 455, metrô Clínicas). Atividades a partir das 8h;
  chegar antes das 8h30.
- **Programação:**

  | Horário | O quê |
  |---|---|
  | 9h20 | Desafio novo revelado |
  | 10h–14h | Competição |
  | 14h40 | Anúncio do Top 10 |
  | 15h–16h30 | Pitches de 5 min |
  | 17h30 | Premiação |

- **Concorrência:** entre 60 e 70 equipes disputam 10 vagas.
- **Credenciamento:** cada integrante faz o seu até 10/12 às 23h59.
- **Equipe:** 3 pessoas. O notebook usado no dia é o de um dos integrantes, já logado no Claude. Nada pode
  depender do PC de outra pessoa.
- **Projeto da fase 1:** o Teto, um app que mostra ao MEI quanto falta para o limite anual de faturamento.
  O repositório fica bloqueado até a final: **não altere o `../teto`**, só leia.

## 2. Ainda não confirmado (ler o regulamento antes de sábado; estado atual na seção 11)

- Se a fase presencial permite usar IA. A fase 1 incentivava o uso.
- Se é permitido levar material preparado, como este kit, com instruções e receita, mas sem código de app.
- Formato da entrega: repositório, link, vídeo, slides?
- A régua de pontuação do júri. Se for publicada, recalibre os pesos da seção 4.

Se o regulamento proibir algo, siga o regulamento.

## 3. Como o júri decide (pesquisa)

**O que as fontes dizem**
- Não existe régua única. A maioria usa de 4 a 5 critérios: impacto, inovação, execução técnica, design e
  apresentação. A parte técnica vale de 20% a 40%, a apresentação de 10% a 20%.
- Complexidade não ganha sozinha: proposta de valor clara vale mais que stack sofisticada.
- Relato de jurado da JetBrains (2026): o vencedor se decide nos minutos de apresentação. Um projeto forte com
  demo confusa perde para um mais simples que o júri entende.
- Demo funcionando ao vivo ganha de projeto ambicioso em slides. Tenha sempre um vídeo de reserva.
- Vencedores costumam ter: problema real e concreto, encaixe no que o organizador e o patrocinador querem,
  originalidade, MVP enxuto (1 a 3 funções centrais) e algo que continua depois do evento.
- **Regra de ouro:** "algo que todo mundo vive + um jeito que ninguém viu". Tem base no princípio MAYA de
  Raymond Loewy (o mais avançado ainda aceitável) e no estudo de Uzzi et al. (Science, 2013): os trabalhos de
  maior impacto são convencionais com uma combinação atípica. O Teto é exemplo disso: o medo de estourar o
  limite e a pilha de notas, mais a IA que lê a foto da nota e a casa enchendo até o teto.

**Conclusão:** arquitetura robusta não ganha hackathon. Em 5 minutos o júri não lê código. Ela vale como
"boa o suficiente": regra de negócio certa, nada quebrando, credibilidade se alguém perguntar.

## 4. Simulações (premissas próprias: confie na ordem, não nas porcentagens)

**Como dividir as 4 horas** (600 finais com 30 equipes, réguas sorteadas a partir das faixas reais)

| Estratégia | Vence |
|---|---|
| Demo + pitch (25% código, 20% demo, 23% pitch) | 8,1% |
| Equilibrado | 4,6% |
| Recorte do problema + momento de impacto | 4,4% (é a que mais entra no Top 10) |
| Só pitch | 2,5% |
| Técnica primeiro (62% no código) | 0,3% |

Mesmo com um júri técnico (técnica 40%), "Técnica primeiro" continua lá embaixo.

**Divisão recomendada:** ~15% entender e recortar o problema, ~25–30% código do fluxo principal, ~15% visual,
~20% momento de impacto da demo, ~20% pitch, ensaio e vídeo de reserva.

**Como escolher a ideia** (65 equipes, 600 finais por processo; ao acaso: Top 10 15%, vitória 1,5%)

| Processo | Top 10 | Vence |
|---|---|---|
| Primeira ideia que surgir | 10–12% | ~1% |
| IA direta, 5 ideias, maior nota | ~20% | ~2% |
| 15 ideias, portas e nota | 33–37% | ~4% |
| Combinação cotidiano × criativo, portas e nota | 53–58% | 10–14% |
| + jurado cético + time escolhe entre 3 | ~62% | ~15% |
| **Mesmo processo com 40 ideias** | **69–80%** | **20–24%** |
| Time sozinho, sem IA | 34–40% | ~5% |

**Lições**
- Gerar bem pesa mais do que dar nota bem.
- Quantidade ajuda, desde que haja filtro.
- IA sem método leva à ideia óbvia, a mesma das outras equipes.
- A IA gera e filtra, e o time decide.

**Limite:** a vantagem da combinação cotidiano × criativo foi colocada nas premissas, então é parcialmente
circular. O que é robusto: gerar muitas, filtrar com rigor e evitar o óbvio.

## 5. O processo do `/desafio` (das 9h20 às 10h)

1. **Decodificar:** quem sofre, o que o patrocinador ganha, palavras-chave do enunciado, o que não vale, o tipo de
   desafio (app, negócio, integração com API do patrocinador, política pública) e o que pesquisar sobre os
   jurados.
2. **Duas listas:** ~15 momentos do dia a dia do usuário e ~10 mecânicas criativas (IA que lê foto ou documento,
   simulação "e se", metáfora visual, alerta na hora certa, voz, jogo). Prefira os blocos que a equipe domina:
   IA lendo documento, painel com risco, simulador.
3. **Cruzar as listas e gerar 40 ideias.**
4. **Portas de eliminação** (reprovou em uma, sai):
   - teste da avó: a dor se entende em uma frase;
   - demo de 30 s com algo mudando na tela;
   - fluxo principal cabe em 2 h;
   - demonstrável em 4 h: parceria, regulação, API ou tecnologia que não controlamos **não elimina** se dá para
     simular na demo com honestidade; só sai o que não dá para demonstrar (ajuste de 09/12, depois do teste do
     `/desafio`);
   - responde ao enunciado, não a um problema vizinho.
5. **Nota de 1 a 5:** dor 25%, encaixe com a dor do usuário 10%, encaixe com o objetivo estratégico do
   patrocinador 10%, familiar + criativo 20%, originalidade 15%, viabilidade em 4 h 10%, negócio depois do evento
   10%. Pelo menos uma das 3 finalistas ataca diretamente o objetivo do patrocinador (ajuste de 09/12: no teste com
   o desafio do Tesouro, o 1º lugar real atacou o objetivo do patrocinador, e o nosso processo tinha eliminado esse
   tipo de ideia).
6. **Jurado cético** (subagente independente, sem saber a preferência) ataca as 5 melhores: "por que não uma
   planilha?", "quem paga?", "quantas equipes vão fazer igual?".
7. **Teste da manchete:** primeira frase do pitch e roteiro da demo de 30 s para cada finalista.
8. **Entregar 3 finalistas** com manchete, roteiro da demo, riscos e critério de desempate (por exemplo: em qual
   ideia quem vai apresentar acredita mais). Depois **parar**: o time decide.
   - A criatividade precisa resolver a dor, não enfeitar. Se dá para tirá-la e nada muda, era enfeite.

## 6. A triagem do Top 10 é o primeiro adversário

São ~65 projetos olhados em poucos minutos cada. Em 30 segundos quem abrir precisa entender:
- README com a manchete na primeira linha: a dor e a solução numa frase, o link do app no ar e um print ou GIF.
- App que abre direto no momento de impacto, com dados fictícios carregados. Sem login, sem tela vazia.
- Vídeo curto de ~1 min, se a entrega permitir. O vídeo da fase 1 provavelmente pesou na classificação.

## 7. Lacunas e como o kit trata cada uma

| Lacuna | Tratamento |
|---|---|
| Regras da final | O time confirma no regulamento (seção 2) |
| Desafio que não é app | O `/desafio` identifica o tipo e muda a abordagem |
| Régua desconhecida | Recalibrar se for publicada |
| Kit não testado | Simulado na quinta |
| Infraestrutura | Checklist: notebook logado, 4G de reserva, tomada |
| Cota de IA acaba no meio do dia | Cadeia com fallback, chave paga de reserva, modo demo sem IA |
| Papéis indefinidos | Papéis fixos: código, visual, pitch e vídeo, contato com mentores |
| Sem plano B | Gatilhos de horário: se X não funcionar até tal hora, corta Y |
| Conflito de git com 3 pessoas | Pastas por pessoa; o B numa branch própria no notebook 2; só o A junta na `main` (atualizado em 09/12) |
| Perguntas do júri | `/pitch` prepara: modelo de negócio, concorrentes, "e se a IA errar?", mercado |
| Jurados e patrocinador | Pesquisa às 9h20, dentro do `/desafio` |
| Dados fictícios fracos | A receita gera dados realistas |
| Telão e sala | Roteiro com fonte grande; ver a sala no dia |
| Logística | Chegar cedo, comida, água |
| Desempate entre o time | Critério pronto na saída do `/desafio` |

## 8. Repositórios

- **`kit-final`**: privado no GitHub, só com ferramentas (instruções, comandos, subagentes, receita). Nenhum
  código de app.
- **Projeto do dia:** repositório **novo**, criado às 10h, ao lado do kit. O primeiro commit tem data e hora da
  final. O `/montar` copia para ele o `CLAUDE.md` e a pasta `.claude/` e sobe a base. É ele que vai para a
  entrega e para a Vercel.

## 9. Regras herdadas do Teto (ver `../teto/AGENTS.md`)

- `src/core` puro: sem I/O, sem relógio, sem rede. Efeitos entram por portas.
- Dinheiro em centavos inteiros. Datas ISO, e "hoje" calculado na borda.
- A IA só propõe; o código decide.
- Lógica de interface em `src/lib` com teste ao lado.
- Tokens de cor com papel; risco nunca indicado só por cor.
- Textos de erro dizem o que fazer.
- Verificar em 375 px e 1440 px, temas claro e escuro.
- Nunca commitar chave nem `.env.local`. Só dados fictícios.
- Commits com nome e e-mail da própria pessoa.

## 10. Agenda até sábado

- **Hoje (08/12):** montar o kit, subir o `kit-final` privado, convidar a equipe, ler o regulamento.
- **Até 10/12:** credenciamento dos três.
- **Quinta (10/12):** simulado completo, das 10h às 14h, com um desafio antigo, cronômetro e pitch. Ajustar o kit.
- **Sexta:** só ajustes e descanso.
- **Sábado:** seguir a programação da seção 1, com o código congelado às 13h30.

## 11. Atualizações de 08/12 (e-mail oficial e página da final)

**O que se sabe**

- Equipe **Claude's Plan**: Miguel, Guilherme e Mateus (3 pessoas; não haverá 4ª). Os papéis são preenchidos depois.
- A final é um **"desafio de programação"**. Os times que mais se destacarem apresentam o pitch no palco: a primeira
  peneira (até 14h) provavelmente avalia **o que foi construído**. Consequência no kit: até as 14h pesa mais a
  **execução técnica visível** (funciona ponta a ponta, código organizado, testes, README técnico claro), sem gastar a
  manhã em arquitetura; o pitch decide depois. A régua do jurado no modo triagem dá 35% à execução técnica, e os
  ensaios do pitch passaram para 14h–15h, depois da entrega.
- **"Até 10 projetos elegíveis por trilha"** (~60–70 times). Não está claro se o desafio é único ou por trilha. O
  `/desafio` trata os dois casos; se for por trilha, prioriza **Pagamentos & finanças** (a nossa).
- O **Google apoia o evento**: Gemini primeiro na cadeia; no pitch, citar tecnologia Google só quando for verdade.
- Jurados e patrocinadores ainda não foram divulgados. Não conhecemos enunciados de finais anteriores.
- A fase 1 incentivava o uso de IA. O projeto da fase 1 continua bloqueado para edições até a final.
- **Atualização de 09/12: modo Teto.** "O projeto enviado permanece bloqueado para edições até a final" sugere que
  ele pode ser liberado lá, e a final pode pedir para **evoluir o Teto** em vez de criar um projeto. O kit cobre os
  dois casos: o `/desafio` pergunta primeiro; no modo Teto, as ideias são funcionalidades para o Teto (com a porta
  "não quebra o que já funciona"), o `/montar` cria uma branch no `../teto` (parte T da MONTAGEM) e a regra
  principal passa a ser o `../teto/AGENTS.md`. Em 09/12, o repositório do Teto não estava arquivado e aceitava push:
  o bloqueio é regra do evento, e nada deve ser escrito nele antes da final. **Trava (09/12):** a parte T só toca
  no repositório real em 12/12 e depois de o time responder "sim" à pergunta da liberação (etapa T0); no simulado e
  em qualquer ensaio, ela roda numa cópia local em pasta descartável, sem remoto e sem push ("Modo ensaio").
- **Atualização de 09/12: modo especificação.** O desafio pode ser um enunciado técnico fechado (especificação, API
  a implementar, integração com a API do patrocinador, avaliação por testes automáticos). Aí gerar 40 ideias é
  desperdício e risco: o `/desafio` pergunta o tipo do enunciado e, se for especificação, entrega requisitos
  numerados com critério de aceite, ambiguidades para perguntar aos organizadores logo cedo, um plano de testes por
  requisito (escritos antes do código) e, só depois, até 3 diferenciais com a porta "não arrisca requisito". O
  `/plano` mantém `docs/REQUISITOS.md` como quadro do dia, e o `/triagem` põe no README a tabela requisito → como foi
  atendido → teste. Combina com o modo Teto.
- **Notebook do dia: Windows.** Os comandos do kit estão em PowerShell 7.
- **Atualização de 09/12: 2 notebooks**, ambos Windows, com o Claude e o `kit-final` clonado. O **A** (notebook 1)
  roda `/desafio`, `/montar` e `/plano` uma vez só, faz o fluxo principal, a regra de negócio, os testes, o deploy,
  os merges e o `/triagem`. O **B** (notebook 2) clona o repositório do projeto e trabalha numa branch própria
  (interface, dados fictícios, momento de impacto, `/checar-demo`). O **C** (só celular) pesquisa jurados e
  patrocinador, conversa com mentores, escreve o pitch desde as 10h, testa o app no celular, grava o vídeo de reserva
  e apresenta. Branches no lugar de worktrees.
- **Contas:** Vercel no plano Hobby (o rollback rápido volta só para o deploy anterior), Supabase, IA Gemini →
  OpenRouter com modelos `:free` (a cota acaba no meio do dia; o Gemini às vezes responde 503). Chave paga de reserva
  ainda em decisão: a receita está pronta para recebê-la, com limite de gasto. Chaves nunca passam por chat.
- **Pitch:** 5 minutos; ainda não se sabe se pode usar slides, se podem ser dois apresentadores, nem o tempo de
  perguntas. O `/pitch` prepara versões com e sem slides.

**Feedback da fase 1:** não recebemos nota nem comentários. Hipótese do time: pesaram o **recorte claro** do problema
(o limite do MEI), o **vídeo** de apresentação e o **app funcionando no ar**. O kit reforça os três: recorte no
`/desafio`, vídeo de reserva às 13h30 e link público desde as 10h15.

**Perguntas enviadas à organização (aguardando resposta)**

| Pergunta | Resposta | Onde muda o kit |
|---|---|---|
| Pode usar IA na final? | | Tudo; se não puder, o kit vira só checklist e receita |
| Pode levar material preparado (este kit)? | | Tudo |
| O desafio é único ou por trilha? | | `/desafio`, etapa 1 |
| Formato da entrega (repositório público? vídeo? duração? slides?) | | `/triagem`, `/montar` (visibilidade), checklist |
| Critérios de avaliação | | Pesos (ver `CLAUDE.md`, "Onde ficam os pesos") |
