# Teste do `/desafio` com um desafio antigo de finanças (08/12)

Teste feito pelo Claude, **sem o time**, para calibrar o `/desafio` antes do simulado. É um registro: o time julga
as finalistas e decide se o processo precisa de ajuste (ver `docs/SIMULADO.md`, "Antes do ensaio").

## O desafio usado

**Hackathon Web3: Tokenização do Tesouro Nacional** (ENAP, Serpro, Banco Central e Tesouro Nacional, 2023). 688
inscritos, 64 equipes, 45 soluções entregues, 18 premiadas. O edital (PDF na biblioteca da ENAP) recusou o acesso
automático; o tema abaixo vem da notícia do resultado no Serpro:
<https://www.serpro.gov.br/menu/noticias/noticias-2023/hackathon-web3-anuncia-vencedores>.

> **Desafio 1:** desenvolvimento de tecnologias para casos de uso com títulos públicos tokenizados para Tesouro
> Direto e Mercado Secundário, a fim de incentivar a adoção por investidores no Brasil e/ou no exterior.

Vencedores do Desafio 1 (só o nome está publicado): 1º LoopiPay, "TPFchain - Tesouro Direto para o mundo"; 2º RGP,
"Credpix"; 3º InteliBlockchain, "TokenX". Geral: 1º Code Creators, "Solução para tokenização do Tesouro Nacional";
2º Guizo, "Green bonds para créditos de carbono"; 3º Vale das Araucárias, "TSR Oráculo".

**Diferenças em relação à final:** o evento durou semanas (não 4 horas) e exigia Web3. O teste aplicou as regras da
final (4 horas, a nossa stack, tokenização simulada no app).

## 1. Decodificar

- **Escopo:** 5 desafios temáticos; escolhemos o 1, o mais perto do usuário final. Tratado como "desafio por
  trilha": todas as ideias são de pagamentos e finanças.
- **Quem sofre:** a Patrícia, 34 anos, deixa o 13º na poupança porque acha o Tesouro "complicado"; quando investe,
  vê o título "cair" na marcação a mercado e se assusta; precisa do dinheiro antes do vencimento e não sabe quanto
  recebe.
- **O que o patrocinador ganha:** mais investidores no Tesouro Direto (dívida financiada pelo varejo), liquidez no
  mercado secundário, um caso de uso visível para a tokenização e o DREX.
- **Palavras-chave:** "títulos públicos tokenizados", "Tesouro Direto", "mercado secundário", "adoção por
  investidores", "no Brasil e/ou no exterior".
- **O que não vale:** cripto especulativa; solução que não usa título público.
- **Tipo de desafio:** *tecnologia obrigatória* (Web3), um caso que o `/desafio` não previa. Adaptação usada: a
  tokenização vira um **registro de frações no núcleo** (`src/core`), com as regras testadas (fracionar, travar como
  garantia, transferir, liberar), e o pitch diz que é simulada. **Achado para o kit:** ver o fim do arquivo.

## 2. Jurados e patrocinador

Jurados: não informados (a notícia fala em 19 jurados, sem nomes). Patrocinador: Tesouro Nacional, que quer mais
gente no Tesouro Direto e usos práticos de título tokenizado.

## 3. Listas e 40 ideias

**Momentos (15):** (a) recebe o 13º e deixa na poupança; (b) vê que a poupança rendeu R$ 3; (c) trava na tela de
escolher título (Selic, IPCA+, Prefixado); (d) vê o título "cair" e entra em pânico; (e) precisa do dinheiro antes
do vencimento; (f) quer investir R$ 30 e acha que não dá; (g) sobra troco no fim do mês; (h) recebe um Pix e quer
guardar uma parte; (i) é estrangeiro ou mora fora e quer investir em real; (j) quer usar o título como garantia e o
banco não aceita; (k) paga juros do cartão tendo dinheiro parado no Tesouro; (l) tem uma meta com data; (m) quer dar
dinheiro de presente; (n) não entende o IR do Tesouro; (o) quer vender o título a outra pessoa.

**Mecânicas (10):** A. IA lendo foto ou documento; B. painel com risco; C. simulador "e se"; D. metáfora visual;
E. alerta na hora certa; F. fração tokenizada; G. comparação com pares; H. linha do tempo; I. transferência social
(presente, grupo); J. garantia programável (fração travada por regra).

1. [a × C] Simulador poupança × Tesouro Selic com o valor do 13º (óbvia)
2. [b × A] IA lê a foto do extrato da poupança e mostra quanto o dinheiro parado deixou de render
3. [c × B] Semáforo do título: 3 perguntas e o código indica Selic, IPCA+ ou Prefixado (óbvia)
4. [d × B+C] "Meu título caiu?": preço de venda hoje × no vencimento, faixa de risco e simulador "e se eu esperar"
5. [e × F] Vender só a fração necessária (R$ 50 de um título de R$ 3.000), não o título inteiro
6. [f × F] Tesouro a partir de R$ 1 em frações tokenizadas (óbvia)
7. [g × F+E] Arredondar as compras e investir o troco no Tesouro (óbvia)
8. [h × E+F] "Pix que rende": uma regra separa X% de cada Pix recebido numa fração do Tesouro Selic
9. [i × F] Estrangeiro compra fração do título com stablecoin
10. [j × J] Título que vira garantia: fração travada e simulador da taxa × rotativo
11. [k × B+J] "Pare de pagar rotativo tendo Tesouro": painel dos juros do cartão e plano de garantia com o título
12. [l × H] Linha do tempo que casa a meta com o vencimento do título (óbvia)
13. [m × I] "Presente que rende": enviar um pedaço de título por link; quem ganha vê crescer
14. [n × A] IA lê a nota de negociação e calcula o IR regressivo
15. [o × F+G] Mercado secundário entre pessoas, com o preço justo calculado pelo código
16. [a × D] O 13º vira tijolos de uma casa que cresce com os juros
17. [b × G] "Pessoas como você já saíram da poupança": comparação com pares
18. [c × voz] Assistente por voz que explica os títulos (óbvia)
19. [d × E] Alerta "seu título caiu, mas no vencimento você recebe X"
20. [e × C] Simulador da reserva de emergência: quanto vender sem perder
21. [h × A] IA lê o comprovante do Pix e sugere quanto investir
22. [l × D] A barra da meta enche com os juros
23. [i × B] Painel de risco-país para o investidor estrangeiro
24. [j × C] Simulador de empréstimo com garantia tokenizada × consignado
25. [k × A] IA lê a fatura do cartão e mostra os juros pagos tendo dinheiro no Tesouro
26. [m × H] Linha do tempo do presente até os 18 anos do sobrinho
27. [o × B] Livro de ofertas do mercado secundário
28. [n × C] Simulador de quando vender pagando menos IR
29. [c × jogo] Quiz sobre títulos com pontos (óbvia)
30. [g × D] Cofrinho visual do troco (óbvia)
31. [j × oráculo] Preço do título atualizado on-chain por um oráculo
32. [h × B] MEI recebe Pix e o imposto do mês fica num título Selic até o vencimento do DAS
33. [a × E] Lembrete no dia do 13º
34. [e × J] Venda da fração 24 horas por dia, 7 dias por semana, com o dinheiro na hora (hoje é D+1)
35. [i × I] Brasileiro no exterior manda Tesouro de presente para a família
36. [m × I] "Vaquinha que rende": o dinheiro da viagem do grupo num título coletivo, cada um com a sua fração
37. [n × H] Linha do tempo do IR regressivo
38. [c × A] IA lê o print de um "investimento milagroso" e compara com o Tesouro
39. [l × F] Carteira de frações por objetivo (óbvia)
40. [j × J] "Caução que rende": o inquilino trava uma fração do Tesouro Selic como garantia do aluguel

## 4. Portas

| Porta | Eliminadas |
|---|---|
| Teste da avó | 2 (23, 27) |
| Demo de 30 s | 1 (18) |
| Cabe em 2 h | 1 (31) |
| Independência | 3 (9, 17, 35) |
| Responde ao enunciado | 3 (14, 21, 38) |

Passaram 30.

## 5. Notas (pesos do kit: dor 25, encaixe 20, familiar + criativo 20, originalidade 15, viabilidade 10, negócio 10)

As 12 primeiras (as outras 18 ficaram entre 2,1 e 3,2; as 8 marcadas "óbvia" ficaram todas abaixo de 3,0):

| # | Ideia | Dor | Enc. | Fam.+cri. | Orig. | Viab. | Neg. | Nota | Por quê |
|---|---|---|---|---|---|---|---|---|---|
| 40 | Caução que rende | 5 | 4 | 5 | 5 | 4 | 4 | **4,6** | Fiador é dor nacional; garantia que rende |
| 10 | Título que vira garantia | 4 | 5 | 4 | 3 | 4 | 4 | **4,1** | Encaixe perfeito, mas parecida com o Credpix |
| 36 | Vaquinha que rende | 4 | 4 | 4 | 4 | 4 | 3 | **3,9** | Social e familiar; negócio mais fraco |
| 11 | Pare de pagar rotativo | 5 | 4 | 3 | 3 | 4 | 4 | **3,9** | Dor enorme; mecânica próxima da 10 |
| 4 | Meu título caiu? | 4 | 4 | 4 | 3 | 5 | 3 | **3,9** | Pânico real; quase não precisa de token |
| 32 | Imposto do MEI que rende | 4 | 3 | 4 | 4 | 4 | 4 | 3,8 | Boa, mas puxa para o MEI |
| 34 | Venda 24/7 | 4 | 5 | 3 | 3 | 4 | 3 | 3,8 | Mostra o ganho do token; demo fria |
| 5 | Vender só a fração | 4 | 5 | 3 | 3 | 4 | 3 | 3,8 | Útil; pouco visual |
| 13 | Presente que rende | 3 | 4 | 4 | 4 | 4 | 3 | 3,7 | Simpática; dor fraca |
| 25 | IA lê a fatura | 5 | 4 | 2 | 3 | 3 | 4 | 3,6 | Teste da criatividade: a IA era enfeite |
| 24 | Garantia × consignado | 4 | 4 | 3 | 2 | 4 | 4 | 3,5 | Variante da 10 |
| 2 | IA lê o extrato | 4 | 4 | 2 | 3 | 4 | 3 | 3,4 | Teste da criatividade: digitar o saldo dá no mesmo |

**Teste da criatividade** (nota máxima 2 em familiar + criativo quando a mecânica é enfeite): aplicado nas 2 e 25.
Nas duas, a IA só poupa a digitação de um número; a dor se resolve igual sem ela.

## 6. Jurado cético (subagente `jurado-cetico`, modo ideias)

**Primeira rodada:** as 5 melhores, em ordem aleatória, sem as notas. O jurado não fez busca na web; os fatos que
citou (lei, produtos existentes, regra do Tesouro Direto) precisam ser conferidos antes de virar argumento.

| Ideia | Nota dele | Ataque principal | O que mudar |
|---|---|---|---|
| 40 Caução que rende | 4,1 | "A Lei do Inquilinato já aceita caução em títulos, e o seguro-fiança e as garantidoras dominam esse mercado. O que o token acrescenta?" | Mostrar o que o papel não faz: o dono verifica a garantia sem cartório e a liberação no fim do contrato é uma regra testada |
| 11 Pare de pagar rotativo | 3,6 | "Corretoras e bancos já oferecem crédito com garantia de investimento. Por que um token?" | Abrir pela dor (os juros do mês na tela); o token é o motivo de a taxa cair |
| 36 Vaquinha que rende | 3,2 | "As caixinhas compartilhadas dos bancos já rendem. E quem paga por isso?" | A fração prova quem pôs quanto; tratar quem desiste antes, com regra de saída |
| 10 Título que vira garantia | 2,8 | "É o caso de crédito com garantia do piloto do DREX; muitas equipes vão trazer" | Duplicata da 11 sem a dor: fundir |
| 4 Meu título caiu? | 2,7 | "Tire a tokenização e nada muda; o app do Tesouro já mostra o preço de venda" | Não responde ao enunciado |

**Maior armadilha apontada:** "isso é só uma tabela no banco?". Defesa: dizer no pitch que é simulação, modelar as
propriedades que importam como regras testadas (travar e destravar por regra; a mesma fração não garante duas
coisas; histórico só de acréscimo, verificável por hash; a rede real atrás de uma porta trocável) e mostrar o teste
que recusa usar a mesma fração duas vezes.

**Notas ajustadas** (problemas reais que ele achou): 40, originalidade 5 → 4 e negócio 4 → 3 (há precedentes), nota
4,6 → 4,4; 11, originalidade 3 → 2, e a 10 fundida nela, nota 3,9 → 3,8; 36, originalidade 4 → 3 e negócio 3 → 2,
nota 3,9 → 3,7; 4, encaixe 4 → 2 e familiar + criativo 4 → 2, nota 3,9 → 3,1.

**Segunda rodada:** com o ajuste, três ideias que ele não tinha visto (32, 34 e 5, com 3,8) passaram a 11. As 34 e
5 foram juntadas numa só ("vender só a fração, a qualquer hora, para outro investidor") e foram ao jurado com a 32:

| Ideia | Nota dele | Ataque principal |
|---|---|---|
| 32 Imposto do MEI que rende | 3,0 | "O DAS é pequeno e fica parado poucos dias: rende centavos. O rendimento é enfeite" |
| 34 + 5 Vender só a fração | 3,0 | "O Tesouro Direto já permite venda parcial (conferir); que dor sobra? E muitas equipes vão fazer o mercado secundário que o enunciado pede" |

Nenhuma das duas passou a 36. A 13 ("Presente que rende", 3,7) empatou com a 36 sem ter ido ao jurado; o desempate
foi a 36 já ter sobrevivido ao ataque.

## 7 e 8. As 3 finalistas

| | Manchete | Nota | Maior força | Maior risco |
|---|---|---|---|---|
| **40 Caução que rende** | "Alugue sem fiador e sem deixar a caução parada: a garantia fica no Tesouro e continua rendendo." | 4,4 | Dor que quase todo mundo já viveu; o token é o produto (garantia verificável e liberada por regra) | "Isso já existe no papel": precisa provar a diferença na demo |
| **11 Pare de pagar rotativo tendo Tesouro** | "Você paga juros do cartão tendo dinheiro no Tesouro: use o título como garantia e pague menos, sem vender." | 3,8 | Dor enorme e um número que choca | Pouco original: crédito com garantia já existe |
| **36 Vaquinha que rende** | "O dinheiro da viagem do grupo rende no Tesouro, e cada um vê o que pôs e o que ganhou." | 3,7 | Familiar e social; a regra de saída resolve a briga | Negócio fraco; caixinhas compartilhadas já existem |

### 40. Caução que rende

- **Demo de 30 s:** (1) a inquilina fictícia vê o contrato de R$ 1.850 por mês e a caução de 3 aluguéis; (2) toca
  "Travar no Tesouro Selic" e a fração aparece travada, com o selo do contrato; (3) troca para a visão do dono: a
  garantia verificada (valor, prazo, histórico); (4) avança para o fim do contrato e a regra libera; (5) tenta usar a
  mesma fração em outro contrato e o app recusa, dizendo por quê.
- **Momento de impacto:** no fim do contrato, a caução volta com o rendimento do Tesouro, lado a lado com o que a
  caução em dinheiro teria rendido (a lei manda depositá-la na poupança; conferir).
- **Fluxo mínimo:** `travar(fracao, contrato)` com a regra que impede a dupla garantia; `liberar(contrato, hoje)` no
  fim do prazo; rendimento em centavos com uma taxa fictícia declarada.
- **Riscos:** "é só uma tabela" (defesa acima); "já existe seguro-fiança" (ele é uma taxa que não volta; conferir).
- **Cortar se atrasar:** o histórico com hash; depois a visão do dono (fica só a liberação).
- **Negócio:** a imobiliária paga por contrato (aluga mais rápido, sem fiador) ou a corretora ganha com a custódia.

### 11. Pare de pagar rotativo tendo Tesouro (com a 10)

- **Demo de 30 s:** (1) o painel mostra a fatura de R$ 2.300 no rotativo e R$ 4.000 no Tesouro; (2) aparece "você vai
  pagar R$ X de juros este mês" (taxa fictícia declarada); (3) toca "Usar o Tesouro como garantia" e a fração fica
  travada, com o limite calculado pela regra; (4) o simulador compara rotativo × crédito com garantia em 12 meses.
- **Momento de impacto:** o número dos juros que deixam de ser pagos, com o título ainda rendendo.
- **Fluxo mínimo:** limite pela garantia (percentual do valor travado), juros das duas opções em centavos, travar a
  fração.
- **Riscos:** originalidade; taxas reais variam (usar fictícias e dizer).
- **Cortar se atrasar:** o detalhe das parcelas; fica só o total.
- **Negócio:** o spread do crédito com garantia; o Tesouro ganha um investidor que não vende o título.

### 36. Vaquinha que rende

- **Demo de 30 s:** (1) o grupo "Chapada 2027", 4 amigos fictícios, meta de R$ 8.000; (2) um deles põe R$ 300 e a
  fração dele cresce; (3) o painel mostra a fração e o rendimento de cada um; (4) um desiste e a regra de saída
  devolve a parte dele com rendimento, sem tirar dos outros.
- **Momento de impacto:** a desistência resolvida pela regra, na hora, sem briga no grupo.
- **Fluxo mínimo:** cotas proporcionais; rateio do rendimento em centavos sem perder centavo; regra de saída.
- **Riscos:** "caixinha compartilhada já existe"; negócio fraco.
- **Cortar se atrasar:** o resgate automático na data; o convite.
- **Negócio:** a corretora pela captação (fraco: é o ponto a resolver se for a escolhida).

**Critério de desempate:** qual demo de 30 s quem vai apresentar consegue contar sem olhar a tela?

**Escolham a ideia.** (Aqui, no teste: julguem se as finalistas parecem vencedoras.)

## Comparação com os vencedores reais

- A finalista 11 (com a 10) é parecida com o **"Credpix"** (2º lugar no Desafio 1; pelo nome, crédito com Pix e
  título como garantia): o processo chegou a um tema que venceu.
- O 1º lugar ("TPFchain - Tesouro Direto para o mundo") foi pelo investidor estrangeiro, que o nosso processo
  eliminou na porta "Independência" (câmbio e regulação). Num evento de semanas isso cabe; em 4 horas, não.
- A finalista 40 não aparece entre as premiadas; é a aposta de originalidade.
- Só temos o nome dos projetos premiados, não a descrição: a comparação é aproximada.

## Achados para o kit (já aplicados em `.claude/commands/desafio.md`)

1. **Tecnologia obrigatória** (aqui, Web3) não estava prevista em "Tipo de desafio". Agora está: usar de verdade se
   couber em 4 h; senão, simular no núcleo com as propriedades que o júri cobra como regras testadas, e dizer que é
   simulado.
2. **Ideia que sobe sem ter passado pelo jurado:** o ajuste das notas fez três ideias não avaliadas passarem uma
   finalista. Agora há uma segunda rodada curta para elas: nenhuma finalista chega ao time sem passar pelo jurado.
3. **Fatos do jurado sem busca:** ele avisou que não buscou na web. As afirmações sobre lei, produtos e regras do
   patrocinador entram como "conferir" no `notas/desafio.md` (o papel 3 confere antes do pitch).
4. **Tempo:** este teste não foi cronometrado de forma comparável (incluiu buscar o edital). A meta de ≤ 25 min
   precisa ser medida no simulado.

## Ajuste do time (09/12)

O 1º lugar real ("TPFchain - Tesouro Direto para o mundo") atacava o **objetivo estratégico do patrocinador**
(atrair investidores, inclusive estrangeiros), e a porta "Independência" eliminou esse tipo de ideia (9 e 35). O
`/desafio` mudou assim:

1. A decodificação escreve explicitamente **o objetivo estratégico do patrocinador** (o que ele ganha como
   instituição), e pelo menos 8 das 40 ideias atacam esse objetivo.
2. O encaixe virou dois critérios de 10%: **dor do usuário do enunciado** e **objetivo do patrocinador**. Pelo menos
   uma das 3 finalistas ataca o objetivo do patrocinador diretamente.
3. A porta "Independência" virou **"Demonstrável em 4 h"**: parceria, regulação, câmbio ou tecnologia que não
   controlamos não eliminam se dá para simular na demo com honestidade (a ideia ganha a marca `(simulado: o quê)`).

Com essas regras, a 9 (estrangeiro compra fração com stablecoin, câmbio simulado) teria passado pelas portas, e
nenhuma das 3 finalistas acima ataca o objetivo de atrair investidores: a 3ª daria lugar a uma ideia `(objetivo)`. O
teste não foi refeito: refaçam no simulado com outro desafio e vejam se a mudança puxa para o lado certo.
