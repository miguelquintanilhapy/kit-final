# Simulado de quinta (10/12, das 10h às 14h)

O kit nunca foi testado de ponta a ponta. O simulado é o único ensaio: o objetivo não é fazer um projeto bom, é
**achar o que falha no kit** enquanto ainda dá para consertar. Mesmos dois notebooks (os **Windows** de
sábado), o mesmo celular do C, mesmas contas e mesmos papéis (A, B e C).

**Os comandos em PowerShell do kit não foram executados num Windows** (foram escritos e conferidos à mão; os
critérios de pronto com `git grep` foram testados no Linux). O simulado é onde eles são testados de verdade: anote
cada comando que falhar e a forma que funcionou.

## Antes do ensaio: calibrar o `/desafio` (quarta à noite ou quinta cedo, ~40 min)

Rode o `/desafio` com **2 ou 3 desafios antigos** cujos vencedores são conhecidos, um por vez, numa sessão nova do
Claude Code no `kit-final` (entre um e outro, `Remove-Item notas -Recurse -Force`). Para cada um:

1. As 3 finalistas **parecem vencedoras**? Compare com os projetos que ganharam de verdade: a finalista teria
   concorrido com eles? Estaria entre as óbvias que muitas equipes fariam?
2. As **portas** eliminaram ideias boas por engano, ou deixaram passar ideias que não cabem em 4 h?
3. Os **pesos** puxaram para o lado certo? (Ex.: se a ideia vencedora real perderia nota por "negócio", talvez o
   peso esteja alto para aquele tipo de desafio.)
4. O comando **parou** no fim, sem escolher pelo time? Levou quanto tempo? (Meta: ≤ 25 min.)

Se não parecerem vencedoras: ajuste primeiro as **listas** (momentos e mecânicas: gerar bem pesa mais que dar nota
bem), depois as **portas**, por último os **pesos**. Anote cada mudança no registro do fim deste arquivo.

## Desafios sugeridos (públicos)

Confira se o enunciado ainda está no ar antes de usar. Cole o texto em `notas/DESAFIO.md`, como no dia.

1. **ClimatonBrasil 2026 (TCU, agosto de 2026)**: hackathon de políticas públicas climáticas com os dados do Painel
   ClimaBrasil; o vencedor foi o ÉcoDados, uma aplicação voltada à gestão pública. Bom para testar o `/desafio` com
   um desafio de **política pública**. Notícias e chamada no portal do TCU:
   <https://portal.tcu.gov.br/imprensa/noticias/climatonbrasil-2026-busca-novas-ideias-para-fortalecer-politicas-publicas-climaticas>
   e o resultado: <https://portal.tcu.gov.br/imprensa/noticias/ecodados-vence-climatonbrasil-2026-com-aplicacao-voltada-a-gestao-publica>.
2. **Hackathon Compras Governamentais (HackSerpro)**: desafio público do Serpro, com manual de orientações técnicas e
   regulamento publicados. Bom para testar **dados abertos e integração**:
   <https://www.serpro.gov.br/menu/quem-somos/inovacao-aberta/hackserpro/hackathon-compras>.
3. **NASA Space Apps Challenge 2025**: ~18 desafios públicos com enunciado completo e dados (ex.: agricultura,
   clima espacial, exoplanetas); vencedores globais anunciados pela NASA. Bom para testar um tema **fora da nossa
   área** (o kit tem que funcionar com qualquer desafio): <https://www.spaceappschallenge.org/2025/challenges/>.

Reserva, mais perto da nossa trilha (finanças): **Hackathon Web3: Tokenização do Tesouro Nacional (ENAP, Serpro e
Banco Central, 2023)**, com edital público e vencedores divulgados:
<https://bibliotecadigital.enap.gov.br/bitstream/1/7818/2/Edital-hackathonSTN.pdf>.

Para o ensaio completo, use um desafio **que ninguém do time leu antes** (o C escolhe e só revela às 9h20).

## O ensaio completo (quinta, das 10h às 14h)

Siga o `docs/CHECKLIST-DIA.md`, seção "No dia", com os horários deslocados: revelar o desafio às 9h20 de quinta e
seguir a tabela. **Comece com `/iniciar`** (modo **Ensaio**; ele pergunta que hora real corresponde às 9h20) e rode-o
de novo a cada fase. Regras:

- **Teste a retomada:** no meio da construção (por volta das 11h30 do ensaio), **feche a conversa, abra uma nova** na
  pasta do projeto e rode `/iniciar`. Ele tem que achar o estado, dizer a hora e a fase certas e seguir sem repetir
  nada. Teste também o `/status` no notebook 2.

- **Cronômetro visível** o tempo todo (celular na mesa). Os gatilhos do `/plano` valem: às 12h, checagem do plano B
  de verdade; às 13h30, código congelado de verdade.
- O `/montar` vai avisar que não é 12/12: use o nome `simulado-<nome>`. Depois do ensaio, **apague o repositório e o
  projeto na Vercel** (ou deixe privado e arquivado), para não confundir com o de sábado.
- Mesmas regras de sábado: dados fictícios, nenhuma chave em commit, commits com o nome de cada pessoa.
- **Às 14h, como no sábado:** dois ensaios do pitch até as 15h e o pitch às 15h, 5 minutos cronometrados, na frente de
  alguém de fora do time se possível (familiar, colega), que depois diz a manchete com as próprias palavras. Ensaiem
  as duas versões (com e sem slides).
- **Modo Teto, numa cópia:** no notebook 1, ensaie a parte T inteira da `docs/MONTAGEM.md` no **modo ensaio**: o
  `/montar` vê que não é 12/12 e clona o Teto numa pasta descartável, sem remoto; T1 a T6 rodam lá (tag e commit só
  locais, sem push nem pull request). Meça o tempo. Confira também a trava: o `/montar` **não** pergunta a
  liberação nem toca no `..\teto` real. No fim, o time apaga a cópia à mão e confere `git -C ..\teto status --short` e
  `git -C ..\teto tag -l 'final*'`, os dois vazios.
- **Avaliação técnica às 14h:** alguém de fora (ou o subagente `jurado-cetico` em modo triagem) olha o repositório
  como a primeira peneira: funciona ponta a ponta? código organizado? testes? README técnico?

## O que anotar durante o ensaio

O C (entre as tarefas, no celular) anota, com o horário:

| O quê | Exemplo |
|---|---|
| Tempo real de cada fase × o planejado | `/desafio` levou 38 min (planejado 25) |
| O `/iniciar` fez só uma fase? Retomou certo na conversa nova? Pediu "sim" onde devia? | Na conversa nova, achou o estado mas errou a hora |
| **Comandos do Windows** que falharam e a forma que funcionou | `Add-Content` juntou na mesma linha do `.gitignore` |
| Qual shell o Claude Code usa para executar comandos (PowerShell ou Git Bash) | Git Bash: os `Copy-Item` da receita viraram `cp` |
| Onde o Claude travou, enrolou ou errou | Etapa 7 da MONTAGEM: `vercel link` pediu confirmação interativa |
| Onde um comando **não parou** quando devia | `/desafio` já recomendou uma ideia |
| Etapas da receita que falharam, e a saída que funcionou | `npm i` falhou por versão do Node |
| Conflitos de git entre os dois notebooks | O B mexeu em `package.json` e o merge do A conflitou |
| O B clonou e rodou `npm ci` em quanto tempo? O convite do repositório chegou? | Convite aceito às 10h40; `npm ci` em 6 min |
| Tarefas do C que acabaram dependendo de computador | O commit do C no notebook 1 levou 6 min, não 2; no GitHub ele aparece com a conta dele? |
| Gatilhos de plano B que dispararam, e se a saída prevista serviu | 12h: IA fora, modo demo salvou |
| Cotas de IA: quantas leituras e quando acabou | OpenRouter 429 às 12h10 |
| O que o jurado cético disse, e se ele estava certo | "Por que não uma planilha" pegou de verdade |
| Tempo real de cada parte do pitch | Demo levou 2:30 (planejado 1:50) |
| O que a pessoa de fora entendeu da manchete | "Um app de... controle de gastos?" |

## Depois do ensaio: ajustar o kit (quinta à tarde, ~1 h)

1. Em 15 min, o time lista as **3 maiores falhas** do kit (não do projeto).
2. Para cada uma, a mudança no arquivo certo:
   - processo de ideias → `.claude/commands/desafio.md` (listas, portas, pesos);
   - receita → `docs/MONTAGEM.md` (etapa, critério de pronto, "Se travar");
   - divisão do tempo e gatilhos → `.claude/commands/plano.md` e o `CLAUDE.md`;
   - pitch → `.claude/commands/pitch.md` e `docs/modelos/roteiro-pitch.md`;
   - logística → `docs/CHECKLIST-DIA.md`.
3. Commit no `kit-final` com o nome de quem fez a mudança (`fix: ajuste do simulado: ...`), push, e `git pull` nos
   dois notebooks de sábado.
4. Registre abaixo.

## Registro dos ensaios

| Data | Desafio usado | Falha encontrada | Mudança no kit |
|---|---|---|---|
| 08/12 (teste do `/desafio` pelo Claude, sem o time) | Hackathon Web3 do Tesouro (2023), Desafio 1 | Tecnologia obrigatória não prevista; ideia não avaliada pelo jurado podia virar finalista | Dois ajustes no `desafio.md` (ver `docs/TESTE-DESAFIO.md`) |
| | | | |
