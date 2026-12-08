---
description: Às 10h. Cria o repositório do dia ao lado do kit e sobe a base na Vercel em ~15 min, seguindo docs/MONTAGEM.md.
argument-hint: "[nome-do-projeto]"
---

# /montar: a base no ar antes de qualquer funcionalidade

Objetivo: **base no ar na Vercel em ~15 min**, com testes, CI e modo demo, **antes** de qualquer funcionalidade. Rode
este comando **dentro do `kit-final`**.

## 0. Conferências rápidas (1 min)

1. Nome do projeto: use `$ARGUMENTS`. Se vier vazio, **pergunte e espere**. Normalize para minúsculas, sem acento,
   com hífen (ex.: `conta-certa`).
2. A ideia escolhida: leia `notas/desafio.md`. Se não houver escolha registrada no fim dele, pergunte qual das
   finalistas o time escolheu e registre.
3. Data: rode `date`. O primeiro commit do projeto precisa ter **data e hora da final (12/12/2026)**. Se hoje não
   for 12/12/2026, avise: "Isto é um ensaio; use um nome como `simulado-<nome>` e apague o repositório depois".
4. O destino `../<nome>` **não pode existir**. Se existir, pare e pergunte (nunca apague nada sem o time pedir).
5. Confirme as ferramentas: `node -v` (24 ou mais nova), `npm -v`, `git --version`, e se `gh` e `vercel` estão
   logados (`gh auth status`, `npx vercel whoami`). Se algo faltar, diga o que fazer (README do kit, "Instalação") e
   siga com o que der.

## 1. Executar a receita

Abra `docs/MONTAGEM.md` e execute a **parte A (etapas 1 a 7), etapa por etapa, na ordem**. A parte B (IA,
gravações, banco, dados realistas) não entra aqui: ela vira tarefa no `/plano`. Em cada etapa:

- Faça o que ela pede, no diretório `../<nome>`.
- Rode o **critério de pronto** da etapa e mostre o resultado (a saída do comando, não um "deu certo").
- Só passe para a próxima quando o critério passar. Se falhar duas vezes, pare, mostre o erro e proponha a saída
  mais curta (a seção "Se travar" da etapa, quando houver).
- Diga em uma linha onde está ("Etapa 4 de 7: pastas, núcleo e tokens, pronto").

Pontos que a receita já resolve e que **não podem ser pulados**:

- O create-next-app **recusa uma pasta que já tem `CLAUDE.md`**: primeiro cria o projeto, depois copia o `CLAUDE.md`
  e a pasta `.claude/` do kit para ele.
- O `notas/desafio.md` vira `docs/DECISAO.md` no projeto (é o contexto do `/plano` e do `/pitch`).
- O primeiro commit é feito **por uma pessoa do time**, com o nome e o e-mail dela (pergunte quem, se o
  `git config user.name` estiver vazio ou for genérico).
- O deploy sai **sem nenhuma variável de ambiente**: o modo demo garante que a página abre. As chaves entram depois,
  por quem as tem, direto no painel da Vercel e no `.env.local` (nunca pelo chat).

## 2. Fechar

Quando a última etapa passar, mostre:

- O link público da Vercel (aberto numa janela anônima, sem pedir login).
- O link do repositório e o último run da CI.
- O que ficou pendente (por exemplo, chaves de IA ainda não configuradas).
- A frase: **"Base no ar. Agora rodem `/plano` dentro de `../<nome>`."** Para isso, abram uma sessão nova do Claude
  Code na pasta do projeto: ela carrega o `CLAUDE.md` e os comandos copiados.
