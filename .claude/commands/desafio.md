---
description: Das 9h20 às 10h. Pergunta se é projeto novo ou evolução do Teto e se o enunciado é aberto ou uma especificação; gera e filtra ideias até 3 finalistas (ou, no modo especificação, requisitos, ambiguidades, testes e diferencial). Para e espera o time.
argument-hint: "[enunciado colado, ou vazio para ler notas/DESAFIO.md]"
---

# /desafio: do enunciado às 3 finalistas

Base: seção 5 do `docs/BRIEFING.md`. **Meta de tempo: entregar as 3 finalistas até ~9h45**, para o time decidir até
~9h50. Seja rápido e enxuto: tabelas curtas, uma linha por ideia. Nada de código.

## Entrada

Rode **só no notebook 1 (A)**, uma vez: o notebook 2 recebe a decisão pelo repositório do projeto
(`docs/DECISAO.md`).

- **Primeira pergunta, antes de tudo: o desafio pede para criar algo novo ou para evoluir o Teto** (o projeto da
  fase 1)? Leia o enunciado e o regulamento; se não estiver escrito, pergunte ao time (e o C pergunta a um
  organizador). A resposta define o **modo**: *projeto novo* (o padrão, tudo abaixo) ou *modo Teto* (a seção
  "Modo Teto" logo abaixo muda algumas etapas). Escreva o modo na primeira linha do `notas/analise.md`:
  `Modo: projeto novo` ou `Modo: Teto`. O `/montar` lê essa linha.
- **Segunda pergunta: o enunciado já define o que construir?** Se é uma especificação, uma API a implementar, uma
  integração com a API do patrocinador ou uma avaliação por testes automáticos, o tipo é **especificação** (seção
  "Modo especificação", abaixo: nada de 40 ideias). Se o enunciado é um problema aberto ("crie uma solução para..."),
  o tipo é **aberto** (as etapas 1 a 8). Na dúvida (um tema com alguns requisitos obrigatórios), é **aberto**, mas os
  requisitos obrigatórios viram portas extras na etapa 4. Escreva na segunda linha do `notas/analise.md`:
  `Tipo: aberto` ou `Tipo: especificação`.
- O enunciado vem em `$ARGUMENTS`. Se vier vazio, leia `notas/DESAFIO.md` (o A cola ali o texto; se o
  enunciado só existir num slide, o C fotografa e manda, e você transcreve a foto). Se nenhum dos dois existir, **pare e peça o enunciado**.
- Pergunte, numa linha só, o que o time já souber: **o desafio é único para todos ou por trilha?**, nome do
  patrocinador, nomes dos jurados, régua de avaliação, formato da entrega. Se não responderem em 1 minuto, siga com o que tiver e marque "não informado".
- Se a régua de avaliação vier junto, **recalibre o bloco PESOS abaixo antes da etapa 5** e diga como ficou.

Salve tudo o que produzir em `notas/analise.md` (crie a pasta `notas/` se precisar; ela está no `.gitignore`). O
`/montar` leva esse arquivo para o projeto.

## Modo Teto: o que muda

Só vale se o modo for **Teto**. As etapas, as portas, os pesos e o jurado cético são os mesmos; mudam estes pontos:

- **Antes da etapa 1 (≤ 3 min):** leia `../teto/README.md` ("O que faz", "Limitações conhecidas", "Estado atual"),
  `../teto/AGENTS.md` (as regras que não se negociam) e `docs/TETO-CRESCIMENTO.md` do kit (onde o Teto pode
  crescer). **Só leia o `../teto`: nada de código nem de branch nesta etapa.**
- **Decodificar:** acrescente **"o que o Teto já tem que serve ao desafio"** (uma linha por recurso existente) e
  **"o que falta no Teto para responder ao desafio"**.
- **Ideias:** as 40 ideias são **funcionalidades para o Teto** que atendem ao desafio, no formato
  `n. [momento] × [mecânica] → [onde no Teto: tela ou módulo]: ideia`. O usuário é o MEI do Teto, salvo se o desafio
  pedir outro (e as `(objetivo)`, que atacam o objetivo do patrocinador, continuam obrigatórias). Use a lista do
  `docs/TETO-CRESCIMENTO.md` como ponto de partida, não como limite; não proponha o que o Teto já faz.
- **Porta a mais: "Não quebra o que já funciona".** Reprova a ideia que:
  - muda o comportamento do fluxo principal (nota → conferir → painel) ou das regras do limite sem testes que provem
    que o antigo continua igual;
  - exige mudar o prompt ou o schema da extração (sobe o `PROMPT_VERSION`, obriga a regravar o eval com a cota do
    dia e pode reprovar a CI), a não ser que o desafio peça isso diretamente;
  - exige migração que apaga ou altera dado existente. Migração nova e **aditiva** passa, marcada
    `(migração: só com o dono do banco)`, porque quem aplica é o dono do banco, e ele precisa estar no evento;
  - exige login (o kit proíbe criar login no dia).
- **Viabilidade em 4 h:** conta a favor reaproveitar o núcleo, as telas e os testes do Teto; conta contra mexer em
  muitos módulos.
- **Jurado cético:** passe também um resumo de 5 linhas do que o Teto já faz, para ele atacar o que é novo, e a
  pergunta "isso é uma funcionalidade nova de verdade, ou o Teto já fazia?".
- **Teste da manchete (etapa 7):** para cada finalista, acrescente **o antes e o depois** (o que a demo mostra no
  Teto de hoje e o que mostra com a funcionalidade nova, em 30 s), **os módulos do Teto que muda** e **o teste que
  prova que o antigo não quebrou**.

## Modo especificação: quando o enunciado já diz o que construir

Vale quando o enunciado é **técnico e fechado**: uma especificação, uma API a implementar, uma integração com a API
do patrocinador, ou uma avaliação por **testes automáticos**. Aí **não gere 40 ideias** (as etapas 3, 4 e 5 não
valem): o risco não é a ideia, é deixar de cumprir um requisito. Combina com os dois modos: num projeto novo ou no
Teto (no Teto, a porta "não quebra o que já funciona" continua valendo para tudo o que se construir).

A etapa 1 (decodificar) e a 2 (jurados e patrocinador) continuam, rápidas: o objetivo do patrocinador e as
palavras-chave ainda servem ao diferencial e ao pitch. Depois, no lugar das etapas 3 a 8:

**E1. Requisitos e critérios de aceite (≤ 10 min).** Transforme o enunciado numa lista numerada, um requisito por
linha, **sem juntar dois num só**:

| ID | Requisito | Critério de aceite (verificável) | Trecho do enunciado | Prioridade |
|---|---|---|---|---|
| R1 | O que o sistema tem que fazer, em uma frase | "Dado X, quando Y, então Z", com valores concretos | a citação exata | obrigatório / desejável |

- Inclua os requisitos **de forma** (nome de rota, formato de entrada e saída, porta, código de status, nome de
  arquivo, linguagem, prazo de resposta) e os **de entrega** (link, repositório, README, vídeo): um avaliador
  automático reprova por um campo com o nome errado.
- Se houver avaliação por testes automáticos: peça o conjunto de testes (ou o exemplo de entrada e saída) e
  registre como roda. Ele vira a fonte da verdade e entra na CI do projeto.
- Se houver API do patrocinador: um requisito R0, "acesso testado" (chave, sandbox, limite de chamadas), que o A
  confere às 10h, antes de qualquer tela. A resposta real gravada no primeiro acesso vira o modo demo.

**E2. Ambiguidades (≤ 5 min), para perguntar logo cedo.** Cada ponto em que o enunciado admite duas leituras:

| # | Ambiguidade | Pergunta exata ao organizador | Suposição provisória, se não responderem até 10h30 | Requisitos afetados |
|---|---|---|---|---|

O C leva as perguntas aos organizadores **assim que a lista sair** (antes das 10h, se der). A suposição provisória
é a leitura mais conservadora (a que cumpre as duas interpretações, quando possível) e fica escrita no README.

**E3. Plano de testes, antes do código (≤ 5 min).** Para cada requisito, pelo menos um teste, com o nome começando
pelo ID (`it("R3: recusa valor negativo com 400", ...)`), para a triagem rastrear requisito → teste:

| ID | Teste | Camada (`src/core`, rota, ponta a ponta) | Entrada | Saída esperada | Caso de borda |
|---|---|---|---|---|---|

No dia, os testes de cada requisito são escritos **antes** do código que o atende (o `/plano` põe isso na ordem das
tarefas): o teste falha, o código o faz passar, e a tabela de requisitos marca o status.

**E4. Só depois, o diferencial (≤ 5 min).** Até 3 candidatos a **momento de impacto** que não arriscam os
requisitos. Para cada um: o que o júri vê, quanto tempo leva, **quais requisitos ele toca** (o ideal: nenhum, ou só
lê o que eles produzem), e o horário-limite para começar. A porta é uma só: **"não arrisca requisito"** (se tocar
o caminho de um requisito, só entra com o teste dele verde antes e depois). Diferencial nenhum começa antes de
todos os requisitos obrigatórios terem teste verde; passou das 12h30, não começa.

Se valer a pena, chame o **`jurado-cetico`** em modo ideias com a lista de requisitos e os diferenciais, e a
pergunta: "o que o avaliador vai cobrar que não está na lista, e que requisito foi lido errado?". Ajuste a lista com
o que ele achar de real.

**E5. Entregar e PARAR.** Mostre, em `notas/analise.md` (o `/montar` o leva como `docs/DECISAO.md`):

1. A tabela de requisitos (quantos obrigatórios, quantos desejáveis).
2. As ambiguidades, com as perguntas prontas para o C levar.
3. O plano de testes.
4. Os diferenciais, com o risco de cada um.
5. A pergunta: **"A leitura dos requisitos está certa? Qual diferencial (ou nenhum)? Depois, rodem `/montar` no
   kit."**

Pare e espere o time. Não escreva código nem teste aqui: os testes são escritos no projeto, depois do `/montar`.

## 1. Decodificar (≤ 5 min)

Responda em tópicos curtos:

- **Escopo: único ou por trilha?** A organização fala em "até 10 projetos elegíveis por trilha", e nossa trilha na
  fase 1 foi **Pagamentos & finanças**. Decida um dos três casos e diga qual vale:
  - *Desafio por trilha* (ou um enunciado por trilha): use o de Pagamentos & finanças e **priorize ideias de
    pagamentos e finanças** em todas as etapas.
  - *Desafio único, mas avaliação ou vagas por trilha*: competimos dentro da trilha. Ideias com um ângulo de
    pagamentos e finanças ganham no encaixe com a dor do usuário (etapa 5), **sem forçar**: a porta "responde ao enunciado" vence.
  - *Desafio único e avaliação geral*: siga o enunciado; finanças é só um bloco que o time domina.
  - Não está claro no enunciado? Diga isso e peça ao C para perguntar a um organizador; enquanto isso, trate
    como "único, com vagas por trilha".
- **Quem sofre:** a pessoa concreta (idade, situação, o momento em que a dor aparece).
- **Qual é o objetivo estratégico do patrocinador?** Escreva explicitamente, numa frase: o que ele ganha **como
  instituição** (mais clientes ou investidores, um mercado novo, custo menor, cumprir uma lei, mostrar uma
  tecnologia), e não só o que o usuário final ganha. Procure no enunciado, no nome do desafio e no que o
  patrocinador anda lançando. Ex.: no desafio do Tesouro de 2023, o usuário era o investidor, mas o objetivo era
  **atrair investidores, inclusive estrangeiros**, para o Tesouro Direto; o 1º lugar real atacou exatamente isso.
  Se o usuário do objetivo for outro (o estrangeiro, o gestor, a empresa), anote quem é.
- **Palavras-chave do enunciado:** as que o júri vai procurar no pitch. Copie as palavras exatas.
- **O que não vale:** o que o enunciado exclui, explícita ou implicitamente.
- **Tipo de desafio:** app comum, modelo de negócio, integração com API do patrocinador ou política pública. Se
  **não** for um app comum, adapte e diga como:
  - *Modelo de negócio:* o produto vira um protótipo clicável do serviço + um simulador com os números do negócio
    (quem paga, quanto, em quanto tempo volta). A demo mostra o simulador mudando o resultado.
  - *Integração com API do patrocinador:* a porta "Demonstrável em 4 h" passa a exigir **testar
    o acesso (chave, sandbox, limite) às 10h**, antes de qualquer tela; o modo demo grava respostas reais da API logo
    no primeiro acesso.
  - *Política pública:* o usuário pode ser o gestor ou o cidadão; a demo mostra uma decisão mudando com o dado
    (dados abertos ou fictícios realistas, nunca dado pessoal). O "negócio depois do evento" vira "quem adota e quem
    paga a operação".
  - *Tecnologia obrigatória* (blockchain, um hardware, uma plataforma do patrocinador): veja se dá para usar de
    verdade em 4 h com a nossa stack (sem trocar de stack). Se não der, simule a tecnologia **no núcleo**, com as
    propriedades que o júri vai cobrar como regras testadas (ex.: num token, travar e destravar por regra, impedir
    que a mesma fração seja usada duas vezes, histórico só de acréscimo), deixe a tecnologia real atrás de uma porta
    trocável e diga no pitch que é simulada. Prefira ideias em que a tecnologia é o produto, não um enfeite.
  - *Outro tipo:* diga qual é e qual etapa abaixo muda.

## 2. Jurados e patrocinador (em paralelo com a etapa 3)

Se os nomes forem conhecidos, pesquise (busca na web, se disponível) e anote em até 3 linhas por pessoa: cargo,
empresa, o que costuma valorizar (falas, posts, projetos), e uma pergunta que provavelmente fará. Faça o mesmo com o
patrocinador: produto principal, público, lançamentos recentes, o que ele quer mostrar. Sem lista? Escreva "a
pesquisar pelo C" e siga. **Use só informação pública e profissional.** A pesquisa sobre os jurados vai para
`notas/jurados.md`, **nunca** para o `notas/analise.md`: este vira `docs/DECISAO.md` num repositório público, e lá não
entra comentário sobre jurados nem sobre outras equipes. O do patrocinador (o que é público sobre o produto) pode
ficar na análise.

## 3. Duas listas e 40 ideias (≤ 10 min)

- **~15 momentos do dia a dia** do usuário em que a dor aparece (concretos: "na fila do caixa", "quando chega o
  boleto", "no domingo à noite fechando a semana").
- **~10 mecânicas criativas.** Prefira os blocos que o time domina (o Teto usou os três): **IA lendo foto ou
  documento**, **painel com risco** (faixas com cor + ícone + texto), **simulador "e se"**. Outras: metáfora visual
  (a casa enchendo até o teto), alerta na hora certa, voz, jogo, comparação com pares, linha do tempo, "modo
  emergência".
- **Cruze as listas e gere 40 ideias**, numeradas, uma linha cada: `n. [momento] × [mecânica]: ideia em uma frase`.
  **Pelo menos 8 delas atacam diretamente o objetivo estratégico do patrocinador** (mesmo que o usuário seja outro);
  marque essas com `(objetivo)`.
  Evite a ideia óbvia (a primeira que qualquer equipe teria): marque com `(óbvia)` as que provavelmente outras
  equipes vão fazer.
- **Se o caso for por trilha (ou com vagas por trilha):** pelo menos metade dos momentos vem do dinheiro do dia a dia
  do usuário do enunciado: pagar, receber, cobrar, dividir uma conta, Pix, boleto, maquininha, parcelamento, juros,
  fatura, dívida, imposto, nota fiscal, renda variável, reserva de emergência, golpe e fraude, orçamento do mês, preço
  e margem de quem vende. Pelo menos metade das 40 ideias tem que ser de pagamentos e finanças.

## 4. Portas de eliminação (reprovou em uma, sai)

Para cada ideia, marque ✔ ou ✘ em cada porta. Mostre só a contagem das eliminadas por porta e a lista das que
passaram.

| Porta | Pergunta |
|---|---|
| Teste da avó | A dor se entende em uma frase, sem jargão? |
| Demo de 30 s | Em 30 s algo muda na tela por causa de uma ação do usuário? |
| Cabe em 2 h | O fluxo principal cabe em 2 h de código, **com a regra testada**, e funciona ponta a ponta (o resto do dia é visual, demo e execução visível)? |
| Demonstrável em 4 h | Dá para mostrar funcionando em 4 h, de forma honesta? |
| Responde ao enunciado | Resolve o problema pedido, e não um vizinho dele? |
| Não quebra o que já funciona (**só no modo Teto**) | Entra no Teto sem mudar o que funciona, sem mexer no prompt da extração e sem migração destrutiva? (ver "Modo Teto") |

**A porta "Demonstrável em 4 h" não elimina o que dá para simular.** Parceria, regulação, câmbio, API de terceiros,
dado de pessoas ou tecnologia obrigatória que não controlamos: se a demo pode simular isso de forma honesta (regra no
núcleo com testes, dados fictícios, resposta gravada, sandbox do patrocinador), a ideia **passa** e ganha a marca
`(simulado: o quê)`, que vai para os riscos e para o pitch ("simulamos X; na vida real, entra Y"). Só sai a ideia que
não dá para demonstrar em 4 h nem simulada (ex.: o valor só aparece com meses de uso real, ou exige hardware que não
temos).

Se sobrarem menos de 8, volte à etapa 3 e gere mais 15 no espaço que mais passou nas portas. Se nenhuma `(objetivo)`
passou, gere mais 8 delas antes de seguir.

## 5. Nota de 1 a 5 com pesos

<!-- PESOS: edite aqui se a organização publicar a régua. A soma tem que dar 100%. -->

| Critério | Peso | O que vale 5 |
|---|---|---|
| Dor | 25% | Dor frequente, cara e sentida por muita gente; o júri já viveu |
| Encaixe: dor do usuário do enunciado | 10% | Resolve o problema do usuário que o enunciado descreve, com as palavras-chave dele; se a avaliação for por trilha, é de pagamentos e finanças |
| Encaixe: objetivo do patrocinador | 10% | Ataca **diretamente** o objetivo estratégico escrito na decodificação; o patrocinador sai com algo que ele quer como instituição |
| Familiar + criativo | 20% | Algo que todo mundo vive + um jeito que ninguém viu, e o jeito **resolve** a dor |
| Originalidade | 15% | Poucas das ~65 equipes vão fazer igual |
| Viabilidade em 4 h | 10% | Fluxo ponta a ponta com regra testável e blocos que dominamos; risco técnico baixo (a primeira peneira olha o que foi construído) |
| Negócio depois do evento | 10% | Quem paga, e por que continua existindo na segunda-feira |

<!-- fim dos PESOS -->

Mostre a tabela das que passaram nas portas: ideia, as 7 notas, a **nota ponderada** (com uma casa decimal) e uma
justificativa de 8 palavras no máximo. Ordene pela nota. Teste da criatividade em cada uma: "se eu tirar a mecânica
criativa, a dor continua resolvida igual?". Se sim, a criatividade é enfeite: nota máxima 2 em familiar + criativo.

## 6. Jurado cético

Chame o subagente **`jurado-cetico`** em **modo ideias** com as **5 melhores**, em ordem **aleatória**, sem as notas
e **sem dizer qual é a preferida**. Passe só: o enunciado, o objetivo estratégico do patrocinador, o que se sabe
dos jurados, e cada ideia em 2 frases (com a marca `(simulado: o quê)`, se houver). Traga a resposta dele resumida (nota, ataque principal, o que mudar) e ajuste as notas se ele achar um
problema real. Diga o que mudou e por quê. Junte as duplicatas que ele apontar (a ideia que sai pode emprestar a
melhor parte para a que fica).

**Se, depois do ajuste, uma ideia que ele não viu entrar entre as 3 primeiras**, mande só essas numa segunda rodada
curta, do mesmo jeito (sem notas, sem preferida). Nenhuma finalista chega ao time sem ter passado pelo jurado.

**Pelo menos uma das 3 finalistas ataca diretamente o objetivo do patrocinador** (nota 4 ou 5 em "Encaixe: objetivo
do patrocinador"). Se nenhuma das 3 primeiras ataca, a 3ª dá lugar à `(objetivo)` mais bem avaliada; se ela ainda
não passou pelo jurado, vai na segunda rodada. Diga qual entrou e qual saiu.

## 7. Teste da manchete (para as 3 melhores depois do jurado)

Para cada finalista:

- **Manchete do pitch:** uma frase com a dor e a solução ("Saiba quanto falta para o teto do seu MEI, antes de
  estourar").
- **Roteiro da demo de 30 s:** 3 a 5 passos, com o que muda na tela em cada um.
- **O momento de impacto:** o instante em que o júri reage (o número que aparece, a casa que enche, o alerta que
  salta). Descreva o que se vê.
- **Fluxo principal mínimo:** as 1 a 3 funções que precisam funcionar de verdade.
- **Riscos** (técnico, de entendimento, de "já vi isso") e **o que cortar se atrasar**, em ordem.
- **Negócio em uma linha:** quem paga e por quê.

## 8. Entregar e PARAR

Termine com:

1. Uma tabela das 3 finalistas: manchete, nota ponderada, **ataca o objetivo do patrocinador?** (sim ou não, e
   como), o que é simulado, maior força, maior risco.
2. Um **critério de desempate** pronto, por exemplo: "em qual delas quem vai apresentar acredita mais?" ou "qual
   demo de 30 s o time consegue contar sem olhar a tela?".
3. A frase: **"Escolham a ideia. Depois, rodem `/montar` no kit"** (no dia, pelo `/iniciar`). (No modo Teto, o `/montar` não cria projeto:
   ele prepara uma branch no `../teto`.)

**Pare aqui e espere a escolha do time.** Não recomende uma ideia como "a certa", não comece a montar, não escreva
código. Quando o time escolher, registre a escolha (e o motivo) no fim de `notas/analise.md`.
