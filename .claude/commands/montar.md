---
description: Às 10h. Cria o repositório do dia ao lado do kit e sobe a base na Vercel em ~15 min, seguindo docs/MONTAGEM.md.
argument-hint: "[nome-do-projeto]"
---

# /montar: a base no ar antes de qualquer funcionalidade

Objetivo: **base no ar na Vercel em ~15 min**, com testes, CI e modo demo, **antes** de qualquer funcionalidade. Rode
este comando **dentro do `kit-final`, só no notebook 1 (A), uma vez**. O notebook 2 (B) não roda o `/montar`: ele
clona o repositório criado aqui (ver `/plano`). Se este é o notebook 2, pare e diga isso.

**O notebook é Windows:** todo comando que você mostrar ao time é **PowerShell 7**, como na `docs/MONTAGEM.md`. Se
você executa comandos por outro shell (por exemplo, o Git Bash), tudo bem, mas o que vai para a tela do time, e os
critérios de pronto, seguem a receita. Preserve o fim de linha LF dos arquivos.

## 0. Conferências rápidas (1 min)

1. Nome do projeto: use `$ARGUMENTS`. Se vier vazio, **pergunte e espere**. Normalize para minúsculas, sem acento,
   com hífen (ex.: `conta-certa`).
2. A ideia escolhida: leia `notas/desafio.md`. Se não houver escolha registrada no fim dele, pergunte qual das
   finalistas o time escolheu e registre.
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
- O `notas\desafio.md` vira `docs\DECISAO.md` no projeto (é o contexto do `/plano` e do `/pitch`).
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
