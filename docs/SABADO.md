# Sábado em uma página

O resumo do dia. Os detalhes estão no [CHECKLIST-DIA](CHECKLIST-DIA.md).

## Quem faz o quê

- **A, notebook 1:** roda o `/iniciar` e escreve o código principal.
- **B, notebook 2:** telas e demo, numa branch própria. Usa o `/status`.
- **C, celular:** pesquisa, pitch e vídeo. Apresenta.

## Ao chegar (8h às 9h20)

1. Tomada, internet e 4G testados.
2. Nos dois notebooks: `git pull` no `kit-final` e no `teto`.
3. Notebook 1: abrir o Claude Code na pasta `kit-final`.

## O dia: um comando só

No notebook 1, digite **`/iniciar`**. Ele faz **uma** coisa, diz o próximo passo e para. Depois, `/iniciar` de novo.
É sempre assim.

| Hora | O que acontece | O que o time faz |
|---|---|---|
| 9h20 | Ele pergunta o modo e pede o enunciado | Responder **Real**. O C fotografa o slide e manda pelo caminho testado na véspera, o A arrasta a foto para a conversa, e o time diz o cenário |
| ~9h25 | Ele entrega a lista do C | O C lê no celular |
| até 9h45 | O `/desafio` dá 3 ideias finalistas (ou, se o enunciado for fechado, os requisitos) | Antes, trocar para o modelo mais forte (`/model`) |
| ~9h50 | Ele pergunta qual ideia vamos fazer | **O time escolhe**. Depois, conversa nova e `/iniciar` |
| 10h | O `/montar` cria o projeto e põe no ar | Dizer **"sim"** duas vezes: para criar o repositório e para o deploy |
| ~10h15 | O `/plano` divide as tarefas | Abrir **conversa nova na pasta do projeto** e `/iniciar`. O B clona o projeto |
| 10h30 às 13h | Construção | A cada alarme do C: `/iniciar` (ele confere testes e prazos e diz o que cortar) |
| 13h | O `/triagem` arruma README e testes; o B roda o `/checar-demo` | Corrigir só o que der até 13h30 |
| **13h30** | **Congelamento** | Dizer **"sim"**. O C grava o vídeo de reserva |
| 13h30 | O `/pitch` monta o roteiro | A e C |
| 14h às 15h | Dois ensaios do pitch, sem mexer no código | |

**Prazos:** finalistas às 9h45 e ideia escolhida até 9h50, app no ar às 10h30, fluxo funcionando às 12h30, congelar às 13h30.

## Se der problema

- **O Claude travou ou ficou lento:** conversa nova e `/iniciar`. Ele sabe onde parou. Sem cota nenhuma: `/login` com
  a conta de outro integrante no mesmo notebook.
- **O `/iniciar` se comportou mal:** usar os comandos à mão: `/desafio`, `/montar`, `/plano` e `/pitch`.
- **Deploy quebrou, a IA caiu, a `main` quebrou, o notebook travou:** seção SOCORRO do CHECKLIST-DIA.

## Nunca

- Chave no chat ou num commit.
- `git push --force`.
- Dado real de gente: só dados fictícios.
- Mexer no Teto sem o "sim" de que a organização liberou.
