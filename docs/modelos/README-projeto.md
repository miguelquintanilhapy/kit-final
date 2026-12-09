<!--
Modelo de README de entrega, focado na triagem do Top 10 (30 segundos por projeto).
O /triagem preenche. Regras: a manchete é a primeira coisa; link e imagem logo depois; nada de chave, dado real ou TODO.
Apague estes comentários na versão final.
-->

# <Nome do projeto>: <manchete com a dor e a solução, uma frase>

**<A mesma manchete em uma frase de benefício, ex.: "Saiba quanto falta para o teto do seu MEI, antes de estourar.">**

👉 **App no ar:** <https://dominio-de-producao.vercel.app> (abre sem login, com dados fictícios)

![<Descrição do print: o momento de impacto, em uma frase>](public/prints/impacto.png)

## Teste em 30 segundos

1. Abra o link acima. Você já está em <tela>, com os dados de <pessoa fictícia>.
2. Toque em **<botão principal>**.
3. Veja <o momento de impacto: o que muda na tela e o que significa>.

<!-- Só se o enunciado era uma especificação (Tipo: especificação no docs/DECISAO.md); senão, apague esta seção. -->
## Requisitos do desafio

**<X> de <Y> requisitos obrigatórios atendidos**, <x> de <y> desejáveis; todos com teste automatizado
(`npm test`; cada teste começa com o ID do requisito).

| ID | Requisito | Como foi atendido | Teste | Status |
|---|---|---|---|---|
| R1 | <nas palavras do enunciado> | <o que o sistema faz, e onde: `src/core/<x>.ts`, rota `<MÉTODO /api/...>`> | [`src/core/<x>.test.ts`](src/core/<x>.test.ts), "R1: <...>" | ✅ atendido |
| R2 | <...> | <...> | <...> | 🟡 parcial: <o que falta> |

**Suposições** (o enunciado admitia duas leituras e não houve resposta a tempo): <ambiguidade> → <o que assumimos
e por quê>.

**Diferencial:** <o momento de impacto, além do que o enunciado pedia>.

## A dor

<2 ou 3 frases: quem sofre, em que momento, quanto custa. Um número com fonte, se houver.>

## Como funciona, em 3 linhas

- <O que a IA faz: "A IA lê <documento> e propõe os campos.">
- <O que o código decide: "Quem decide <a regra> é código testado; você confere antes de qualquer valor contar.">
- <O seguro: "Se a IA cai, o app segue com respostas gravadas ou preenchimento manual.">

---

## O que faz

- <Função 1 do fluxo principal>
- <Função 2>
- <Função 3, se houver>

## Por dentro

| Camada | Pasta | O quê |
|---|---|---|
| Regra de negócio | `src/core` | Pura (sem I/O, sem relógio, sem rede) e testada |
| Servidor | `src/server` | IA com fallback (<modelos>), validação com Zod, modo demo |
| Interface | `src/app`, `src/components`, `src/lib` | Mobile-first, temas claro e escuro, acessível |

Stack: Next.js 16, Tailwind CSS v4, <Supabase, se usado>, Vercel. Testes: `npm run check` (<N> testes).

## Rodar localmente

```powershell
git clone <url-do-repositório>
cd <nome>
npm install
npm run dev   # http://localhost:3000; sem chaves, roda em modo demo
```

Para usar a IA de verdade: copie `.env.example` para `.env.local` e preencha as chaves (nunca commite esse arquivo).

## Escolhas de escopo

<O que ficou de fora de propósito para o fluxo principal ficar impecável em 4 horas, e o próximo passo de cada um.
Ex.: "Sem login: a demo usa um perfil fictício. Autenticação é o primeiro passo para uso real.">

## Equipe

Feito na final do Hack Brasil 2026 por <Nome 1>, <Nome 2> e <Nome 3>.

> Todos os dados da demonstração são fictícios.
