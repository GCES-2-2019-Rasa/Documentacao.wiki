## Equipes

### Lucas Lermen e Lucas Penido

- **Issue a ser resolvida:** [Luis Schema Version incompatibility](https://github.com/RasaHQ/rasa/issues/1790)

- **O que foi feito:** A Microsoft continua lançando novas versões periodicamente para o Luis, aparentemente não há nada sendo alterado no arquivo JSON. Com isso estamos conversando com a equipe do Rasa para decidirmos a melhor forma de resolver o problema para que mesmo com uma nova atualização o Rasa continue suportando a versão mais atual do Luis.

- **Pull Request aberto:** Nenhum

### Luciana

- **Issue a ser resolvida:** [Silent failure when the number of intents is less than 2 #4390](https://github.com/RasaHQ/rasa/issues/4390)

- **O que foi feito:** Tive problemas com o ambiente e por isso precisei rodar o projeto em uma maquina virtual. Estou vendo se consigo instalar a minha versão do Rasa e se as modificações deram certo.

- **Pull Request aberto:** Nenhum

### Vinicius Lima

- **Issue a ser resolvida:** [Utterance Replication Checker](https://github.com/RasaHQ/rasa/issues/4566)

- **O que foi feito:** Foi adicionado um novo método na classe Validator que verifica se não há repetições de exemplos entre intenções distintas. Caso haja alguma repetição, um warning é mostrado para o usuário

- **Pull Request aberto:**
  - [Add validation for duplicated data example in multiple intents](https://github.com/RasaHQ/rasa/pull/4598)
  - [Remove intents before saving to nlu data file](https://github.com/RasaHQ/rasa/pull/4497)

### Ícaro Pires

#### Issue 1

- **Issue a ser resolvida:** [Run tests in parallel](https://github.com/RasaHQ/rasa/issues/4402)

- **O que foi feito:** Resolvi os problemas de salvamento dos modelos em paralelo e ajustei algumas coisas menores sobre o paralelismo. Também fiz vários testes com números diferentes de jobs para tentar melhorar o desempenho no CI

- **Pull Request aberto:** [Run tests in parallel](https://github.com/RasaHQ/rasa/pull/4504)
