# Onde o Teto pode crescer (para o modo Teto)

Lista de ideias, **sem código**, para o caso de a final pedir para **evoluir o projeto da fase 1** em vez de criar
um novo. O `/desafio` no modo Teto usa esta lista como ponto de partida, junto com o enunciado (não como limite: a
ideia que vence é a que responde ao desafio).

Fontes: `../teto/docs/PLANO.md`, `../teto/docs/TAREFAS.md`, `../teto/docs/ARCHITECTURE.md`,
`../teto/docs/DATA-MODEL.md`, `../teto/docs/AI-ENGINEERING.md`, `../teto/docs/SEGURANCA.md`,
`../teto/docs/INTERFACE.md`, `../teto/docs/mei-rules.md` e o `README.md` ("Limitações conhecidas" e "Depois do
hackathon"), lidos no clone local em 09/12 (último commit de 30/11). **Nada foi escrito no Teto.** No dia, confira
de novo: o Teto pode ter mudado.

## O que o Teto já tem (para não propor o que existe)

Leitura de nota, recibo e comprovante de Pix com IA (cadeia Gemini → OpenRouter, com failover, cooldown, cota e
validação); o usuário confere e só receita `confirmada` conta. Painel com faixa de risco, a "sala" do limite,
previsão linear de quando estoura e o DAS com atalho. Limite proporcional no ano de abertura. Simulador "e se eu
aceitar uma venda de R$ X?". Histórico mês a mês com busca, correção e cancelamento. Conferência do extrato (CSV do
Inter, Nubank e PicPay, lida no navegador). Alertas por e-mail a 80%, 90%, 100% e 120% (cron diário). Relatório do
ano em CSV. Tela "Como a IA lê". Tema claro e escuro, "ocultar valores", instalável. Sem login (perfil único).

## Como ler a tabela

- **Banco:** "não" = sem mudança no Supabase; "tabela reservada" = a tabela já existe e não é usada; "migração" =
  precisa de uma migração nova (`supabase/migrations/0003_...`), **aditiva**, que **só o dono do banco aplica**.
- **IA:** "não" = não toca no prompt nem no schema; "sim" = mexe no prompt ou no schema, então sobe o
  `PROMPT_VERSION` e regrava o eval (`npm run eval:record`, gasta a cota gratuita do dia; ver `../teto/AGENTS.md`).
- **Tamanho em 4 h:** P (cabe com folga, com testes e demo), M (cabe se for a única coisa), G (não cabe).
- **Risco de quebrar:** o quanto mexe no que já funciona (o fluxo nota → conferir → painel, as regras do limite, o
  eval na CI).

## A lista

| # | Ideia | Dor que resolve | Onde mexe | Banco | IA | Tamanho | Risco |
|---|---|---|---|---|---|---|---|
| 1 | **Cobrar com Pix e já lançar**: o MEI digita o valor, o Teto gera o Pix copia e cola (BR Code estático do Banco Central, com a chave Pix do MEI) e, quando ele confirma o recebimento, a receita entra no limite | Recebe por Pix e esquece de lançar; não sabe quanto do limite aquela venda come | `src/core` (montar o BR Code e o CRC, puro e testável), tela nova, simulador | não, se a chave Pix ficar no aparelho (como as preferências); guardar no perfil (`mei_profiles`) seria migração | não | M | baixo |
| 2 | **Persistir o extrato e a conciliação** (hoje o CSV some ao fechar a aba) | Conferiu o extrato, fechou a aba, perdeu tudo | `src/server` (repositório), tela do extrato | tabela reservada (`bank_entries`, `reconciliation_links`) | não | M | médio |
| 3 | **Mais bancos no extrato** (Itaú, Bradesco, Caixa, Mercado Pago, C6...), com arquivos fictícios | O extrato do meu banco não é aceito | `src/lib/statement.ts` e testes | não | não | P | baixo |
| 4 | **Lembrete do vencimento do DAS** por e-mail, com o valor certo pela atividade (R$ 82,05, R$ 86,05 ou R$ 87,05) | Esquece o dia 20 e paga multa | `src/core/das.ts`, alertas, cron, perfil (atividade) | migração (data por mês e atividade no perfil) | não | M | médio |
| 5 | **Virada do ano**: o limite de 2027 (R$ 110.000, previsto em lei e condicionado) e, para quem passou até 20% em 2026, o aviso de que será desenquadrado em janeiro e o prazo para comunicar | Não sabe o que acontece em 1º de janeiro | `src/core` (`rulesFor`, risco), Painel, Regras | não | não | P | médio (mexe na regra do limite: testes de borda) |
| 6 | **Relatório Mensal de Receitas Brutas** no formato do Anexo X, em PDF, mês a mês | É obrigação manter o relatório; o MEI não sabe como | `src/lib/report.ts`, tela do relatório | não | não | P | baixo |
| 7 | **Previsão com sazonalidade** (hoje é linear): dezembro forte, janeiro fraco | A previsão erra em quem vende mais no fim do ano | `src/core/projection.ts` e testes | não | não | P | médio (muda um número do Painel) |
| 8 | **"Quanto posso vender por mês até dezembro"**: a meta mensal para não estourar, no Simular | Quer planejar, não só reagir | `src/core/scenario.ts`, `src/lib/simulate.ts`, Simular | não | não | P | baixo |
| 9 | **Notas para conferir**: guardar a nota lida e ainda não confirmada como `pendente` (o código já mostra esse status em várias telas) | Leu a nota, foi atender um cliente, perdeu a leitura | caso de uso de envio, Painel, Histórico | não (o status existe) | não | M | médio (mexe no fluxo principal) |
| 10 | **Custo do estouro com alíquotas por anexo** do Simples (hoje é 6% rotulado como estimativa) | O custo mostrado é aproximado demais | `src/core`, simulador | não | não | P | baixo, se continuar rotulado como estimativa |
| 11 | **Explicação do Painel com guarda numérica** (ideia 4 do AI-ENGINEERING): a IA escreve a frase, o código confere cada número | O Painel informa, mas não explica | `src/server` (novo uso da IA), Painel | não | sim (prompt novo, sem mudar o da extração) | M | médio (cota de IA no dia) |
| 12 | **Extração dupla por risco** (ideia 5 do AI-ENGINEERING): nota de valor alto é lida por dois modelos e só passa se concordarem | Um erro de leitura numa nota grande estoura o limite sem ninguém ver | roteador da extração, eval | não | sim | M | alto (mexe na extração e no eval) |
| 13 | **Extrato em PDF** lido pela IA (hoje só CSV) | Meu banco só exporta PDF | extração (tipo de documento novo), extrato | não | sim (schema novo) | G | alto |
| 14 | **Notificação no celular** (o app já é instalável): o alerta de 80% chega como push | Não lê e-mail | service worker, inscrição, chaves | migração (inscrições) | não | M | médio |
| 15 | **Teste de interface com Playwright** (tarefa A4 da fase 1) | Execução técnica visível; não é funcionalidade de demo | `e2e/` | não | não | P | nenhum |
| 16 | **Rate limit por IP** (regra de firewall da Vercel) e **CSP com nonce** | Segurança; invisível na demo | configuração da Vercel; a CSP está no `next.config.ts` | não | não | P | baixo (a CSP errada quebra a tela inteira: testar no build) |
| 17 | **Autenticação e vários MEIs** | O primeiro passo para dados reais | tudo | migração | não | G | alto. E o kit proíbe criar login no dia |

## O que pesar ao escolher (no `/desafio`, modo Teto)

- **Cabe em 4 h e não quebra:** as P e M de risco baixo (1, 3, 5, 6, 8, 10) são as candidatas naturais. As que
  precisam de migração (4, 14) dependem do **dono do banco** estar no evento para aplicar; sem ele, corte.
- **Não mexa no prompt da extração** se der para evitar: subir o `PROMPT_VERSION` obriga a regravar o eval, gasta a
  cota do dia e pode reprovar a CI (limiares de 75% de acerto e 10% de erro silencioso).
- **A demo precisa de um "antes e depois" visível:** a ideia ganha se o júri vê, em 30 s, o que o Teto não fazia e
  agora faz.
- **Encaixe na trilha:** 1 (Pix) e 2 e 3 (extrato do banco) são as mais de pagamentos; 4, 5 e 6 são de obrigação
  fiscal do MEI.
- Questões de negócio ainda sem fonte oficial (data de emissão × recebimento, DAS de excesso) **não** viram
  funcionalidade: o Teto não afirma o que não confirmou (`../teto/docs/mei-rules.md`).
