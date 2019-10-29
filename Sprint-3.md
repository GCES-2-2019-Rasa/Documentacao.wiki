## Equipes

### Lucas Lermen e Lucas Penido

- **Issue a ser resolvida:** [Luis Schema Version incompatibility](https://github.com/RasaHQ/rasa/issues/1790)

- **O que foi feito:** A exceção foi substituida por um warning e foi feita uma validação da estrutura do JSON acerca da presença de intents, utters e entities.

- **Pull Request aberto:** [Luis Schema Version incompatibility](https://github.com/GCES-2-2019-Rasa/rasa/pull/6)

### Luciana

- **Issue a ser resolvida:** [Silent failure when the number of intents is less than 2](https://github.com/RasaHQ/rasa/issues/4390)

- **O que foi feito:** O problema foi resolvido, e o PR aberto para o fork dentro da organização, porém ainda faltam os testes. 

- **Pull Request aberto:** [Raise a exception when the number of intents is equal one](https://github.com/GCES-2-2019-Rasa/rasa/pull/5)

### Vinicius Lima

- **Issue a ser resolvida:** [Utterance Replication Checker](https://github.com/RasaHQ/rasa/issues/4566)

- **O que foi feito:** Foi adicionado um novo método na classe Validator que verifica se não há repetições de exemplos entre intenções distintas. Caso haja alguma repetição, um warning é mostrado para o usuário

- **Pull Request aberto:**
  - [Add validation for duplicated data example in multiple intents](https://github.com/RasaHQ/rasa/pull/4598)
  - [Remove intents before saving to nlu data file](https://github.com/RasaHQ/rasa/pull/4497)

### Ícaro Pires

#### Issue 1

- **Issue a ser resolvida:** [Rasa shell hangs forever on `/stop`](https://github.com/RasaHQ/rasa/issues/4630)

- **O que foi feito:** Adicionei alguns sleep estratégicos para que o event loop fosse liberado para outras tasks quando o `rasa shell` era executado

- **Pull Request aberto:** [Yield event loop while receiving messages on rasa shell](https://github.com/RasaHQ/rasa/pull/4677)

#### Issue 2

- **Issue a ser resolvida:** [Rasa shell panics on CTRL + D](https://github.com/RasaHQ/rasa/issues/4632)

- **O que foi feito:** Investiguei a causa do problema e como consertá-lo, descobri que para fazer a issue, na verdade a contribuição deveria ser feita numa biblioteca mantida pelo próprio rasa, mas em outro repositório.

- **Pull Request aberto:** <Nenhum>

### João Robson

- **Issue a ser resolvida:** [rasa data validate should fail early if domain cannot be read](https://github.com/RasaHQ/rasa/issues/4619)

- **O que foi feito:** Foi adicionado um novo método na classe Validator que verifica se o arquivo do domínio não é vazio. Caso o arquivo seja inválido, a validação é interrompida para reduzir o tamanho do log.

- **Pull Request aberto:**
  - [Exit early if domain file is invalid](https://github.com/RasaHQ/rasa/pull/4661)
