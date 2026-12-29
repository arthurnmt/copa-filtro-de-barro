# Copa Filtro de Barro

Pendências a dois em forma de copa: um pede, o outro faz, e quem não faz dá desculpa. Tem urgência, prazo, cobranças julgadas, notas e placar.

Site: https://arthurnmt.github.io/copa-filtro-de-barro/

## Como funciona

- Tudo fica em `index.html`, sem etapa de build.
- Cada um cria o próprio PIN de 6 números no primeiro acesso (Firebase Authentication). Os pedidos ficam no Cloud Firestore.
- As regras do banco só deixam o casal ler e escrever. Cada um cria, edita e confirma apenas as tarefas do outro.
- A configuração do Firebase no código identifica o projeto e pode ser pública. Ela não dá acesso aos dados.

## Dados no Firestore

| Coleção | Conteúdo |
| --- | --- |
| `itens` | Tarefas, com urgência, prazo, quem pediu, conclusão e nota |
| `falas` | Cobranças e desculpas |
| `abas` | Abas criadas além das fixas |
| `contas` | Quem já criou o PIN (o PIN não fica aqui) |
