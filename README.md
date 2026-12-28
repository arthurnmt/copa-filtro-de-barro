# Pendências do casal

Lista de pendências a dois: um pede, o outro faz, e quem não faz dá desculpa. Tem urgência, prazo, cobranças julgadas, notas e placar.

Site: https://arthurnmt.github.io/pendencias-do-casal/

## Como funciona

- Tudo fica em `index.html`, sem etapa de build.
- O login é pelo Google (Firebase Authentication) e os pedidos ficam no Cloud Firestore.
- As regras do banco só deixam o casal ler e escrever. Cada um cria, edita e confirma apenas as tarefas do outro.
- A configuração do Firebase no código identifica o projeto e pode ser pública. Ela não dá acesso aos dados.

## Dados no Firestore

| Coleção | Conteúdo |
| --- | --- |
| `itens` | Tarefas, com urgência, prazo, quem pediu, conclusão e nota |
| `falas` | Cobranças e desculpas |
| `abas` | Abas criadas além das fixas |
| `acesso` | Conta liberada para a segunda pessoa |
| `pedidos` | Pedidos de entrada esperando liberação |
