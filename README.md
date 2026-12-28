# Pendências do casal

Lista de pendências a dois, com uma aba para cada um: pedidos com link, ordem de urgência, prazo, cobranças, desculpas, notas e placar.

Tudo fica em um único arquivo, `index.html`, sem etapa de build.

## Onde funciona

A página guarda os pedidos no banco de dados dos artefatos do Claude (`window.claude.use("db")`). Aberta fora do Claude, inclusive pelo GitHub Pages, ela mostra o visual, mas não carrega nem salva pedidos.

Para rodar em outro endereço, é preciso trocar a função `liga()` e as chamadas a `db` por outro banco, como Firebase ou Supabase, com login para os dois.

## Dados

| Coleção | Conteúdo |
| --- | --- |
| `itens` | Pedidos: título, link, aba, urgência (1 a 4), prazo, recado, quem pediu, data de conclusão e nota |
| `falas` | Cobranças e desculpas de cada pedido |
| `abas` | Abas criadas além das fixas |

Os pedidos não ficam neste repositório.
