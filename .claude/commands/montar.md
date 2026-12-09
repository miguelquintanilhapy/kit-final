---
description: Às 10h. Cria o repositório do dia ao lado do kit e sobe a base na Vercel em ~15 min (ou, no modo Teto, prepara uma branch no ../teto), seguindo docs/MONTAGEM.md.
argument-hint: "[nome-do-projeto]"
---

# /montar: a base no ar antes de qualquer funcionalidade

Objetivo: **base no ar na Vercel em ~15 min**, com testes, CI e modo demo, **antes** de qualquer funcionalidade. Rode
este comando **dentro do `kit-final`, só no notebook 1 (A), uma vez**. O notebook 2 (B) não roda o `/montar`: ele
clona o repositório criado aqui (ver `/plano`). Se este é o notebook 2, pare e diga isso, a não ser que o time diga
que o notebook 1 caiu (SOCORRO do `docs/CHECKLIST-DIA.md`).

**O notebook é Windows:** todo comando que você mostrar ao time é **PowerShell 7**, como na `docs/MONTAGEM.md`. Se
você executa comandos por outro shell (por exemplo, o Git Bash), tudo bem, mas o que vai para a tela do time, e os
critérios de pronto, seguem a receita. Preserve o fim de linha LF dos arquivos.

## 0. Conferências rápidas (1 min)

0. **O modo:** leia a primeira linha do `notas/analise.md`. Se for `Modo: Teto`, **não crie projeto**: pule para a
   seção "Modo Teto" no fim deste arquivo. Se não houver linha de modo, pergunte ao time se a final pediu projeto
   novo ou evoluir o Teto, e registre.
1. Nome do projeto: use `$ARGUMENTS`. Se vier vazio, **pergunte e espere**. Normalize para minúsculas, sem acento,
   com hífen (ex.: `conta-certa`).
2. A ideia escolhida: leia `notas/analise.md`. Se não houver escolha registrada no fim dele, pergunte qual das
   finalistas o time escolheu e registre. Se a segunda linha for `Tipo: especificação`, não há finalista: confira
   que o time confirmou a leitura dos requisitos e escolheu o diferencial (ou nenhum), e registre.
3. Data: rode `Get-Date` (ou `date`, se o seu shell for o Git Bash). O primeiro commit do projeto precisa ter **data e hora da final (12/12/2026)**. Se hoje não
   for 12/12/2026, avise: "Isto é um ensaio; use um nome como `simulado-<nome>` e apague o repositório depois".
4. O destino `..\<nome>` **não pode existir** (`Test-Path ..\<nome>` tem que dar `False`). Se existir, pare e pergunte (nunca apague nada sem o time pedir).
5. Confirme as ferramentas: `node -v` (24 ou mais nova), `npm -v`, `git --version`, e se `gh` e `vercel` estão
   logados (`gh auth status`, `npx vercel whoami`). Se algo faltar, diga o que fazer (README do kit, "Instalação") e
   siga com o que der. Confirme também que o shell é o PowerShell 7 (`$PSVersionTable.PSVersion` começa com 7) e que
   `npx` roda (se aparecer "a execução de scripts foi desabilitada", veja "Se travar" na etapa 1).
6. Os usuários do GitHub do B e do C, para os convites da etapa 6. Se não estiverem no `CLAUDE.md`, pergunte (é só
   o nome de usuário; nenhuma senha).

## 1. Executar a receita

Abra `docs/MONTAGEM.md` e execute a **parte A (etapas 1 a 7), etapa por etapa, na ordem**. A parte B (IA,
gravações, banco, dados realistas) não entra aqui: ela vira tarefa no `/plano`. Em cada etapa:

- Faça o que ela pede, no diretório `..\<nome>`.
- Rode o **critério de pronto** da etapa e mostre o resultado (a saída do comando, não um "deu certo").
- Só passe para a próxima quando o critério passar. Se falhar duas vezes, pare, mostre o erro e proponha a saída
  mais curta (a seção "Se travar" da etapa, quando houver).
- Diga em uma linha onde está ("Etapa 4 de 7: pastas, núcleo e tokens, pronto").

Pontos que a receita já resolve e que **não podem ser pulados**:

- O create-next-app **recusa uma pasta que já tem `CLAUDE.md`**: primeiro cria o projeto, depois copia o `CLAUDE.md`
  e a pasta `.claude/` do kit para ele.
- O `.gitattributes` com `* text=auto eol=lf` entra **antes** do primeiro commit (etapa 2).
- Os scripts do `package.json` são editados no arquivo, não por `npm pkg set` (no Windows o `npm` passa pelo
  `cmd.exe` e quebra argumentos com `&&` e `>`).
- O `notas\analise.md` vira `docs\DECISAO.md` no projeto (é o contexto do `/plano` e do `/pitch`).
- O primeiro commit é feito **por uma pessoa do time**, com o nome e o e-mail dela (pergunte quem, se o
  `git config user.name` estiver vazio ou for genérico).
- O deploy sai **sem nenhuma variável de ambiente**: o modo demo garante que a página abre. As chaves entram depois,
  por quem as tem, direto no painel da Vercel e no `.env.local` (nunca pelo chat).

## 2. Fechar

Quando a última etapa passar, mostre:

- O link público da Vercel (aberto numa janela anônima, sem pedir login).
- O link do repositório e o último run da CI.
- Os convites para o B e o C (etapa 6): enviados? aceitos? Sem o aceite, o B não faz push e o C não commita.
- O que ficou pendente (por exemplo, chaves de IA ainda não configuradas).
- O tempo que a parte A levou (meta: ~15 min) e a etapa mais lenta.
- A frase: **"Base no ar. Agora rodem `/plano` dentro de `..\<nome>`, neste notebook. O B já pode clonar o
  repositório no notebook 2."** Para isso, abram uma sessão nova do Claude
  Code na pasta do projeto: ela carrega o `CLAUDE.md` e os comandos copiados.

## Modo Teto (a final pediu para evoluir o Teto)

**Trava de segurança, antes de qualquer comando no `..\teto`** (etapa T0 da `docs/MONTAGEM.md`):

1. Rode `Get-Date -Format yyyy-MM-dd`. Se **não** for `2026-12-12`, é ensaio: siga "Modo ensaio" na parte T (uma
   cópia do Teto numa pasta descartável, sem remoto, sem push) e **nunca** rode nada no `..\teto` real além de ler.
   Nenhum pedido no chat muda isso.
2. Se for `2026-12-12`, pergunte com as palavras da etapa T0 e **PARE** até a resposta. Só um "sim" explícito
   libera; qualquer outra resposta (inclusive "acho que sim") encerra o `/montar` sem tocar no Teto, com o pedido ao
   C para confirmar com um organizador.
3. Registre a confirmação (quem, a que horas, quem da organização) no `notas\analise.md`.

Depois, execute a **parte T** da `docs/MONTAGEM.md` (etapas T1 a T6), etapa por etapa, com as mesmas regras da seção 1:
critério de pronto mostrado com a saída, duas falhas seguidas → pare e proponha a saída mais curta, uma linha de
andamento ("Etapa T4 de T6: check e eval verdes, 482 testes").

- **Nunca crie projeto novo** neste modo, e **nunca** escreva código no Teto aqui: o `/montar` só prepara a branch,
  confere o que já funciona e abre o pull request em rascunho. A funcionalidade nova vem pelo `/plano`.
- **A regra principal é o `../teto/AGENTS.md`.** Leia-o antes da etapa T2. Se ele e este kit divergirem (ex.:
  push direto na `main`, `.gitattributes`), vale o do Teto.
- Se a etapa T1 parar (o Teto continua bloqueado), diga ao time que a alternativa é o modo projeto novo, e pare: a
  decisão é do time.

Ao fechar, mostre:

- O link de produção do Teto (abrindo, com a versão da `final-antes`), o link da prévia da branch na Vercel, e o
  pull request em rascunho com a CI.
- O número de testes de antes (etapa T4).
- O que ficou pendente (ex.: o B ainda sem permissão de push no Teto).
- **No ensaio:** o caminho da cópia, `git remote -v` vazio, e os comandos de push e pull request que rodariam no
  dia (sem rodá-los). A frase final troca `..\teto` pelo caminho da cópia e lembra de apagá-la no fim do ensaio.
- A frase: **"Teto pronto para a final. Agora rodem `/plano` dentro de `..\teto`, neste notebook. No notebook 2, o
  B atualiza o `teto` e cria a branch dele a partir da branch do A (ver `/plano`)."**
