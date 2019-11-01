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

- **Issue a ser resolvida:** [Add template id to bot event](https://github.com/RasaHQ/rasa/issues/4424)

- **O que foi feito:** Melhorar o evento de resposta do bot para incluir o `template name` nos metadados da resposta do bot.

- **Pull Request aberto:** <Nenhum>

### Ícaro Pires

#### Issue 1

- **Issue a ser resolvida:** [Rasa shell hangs forever on `/stop`](https://github.com/RasaHQ/rasa/issues/4630)

- **O que foi feito:** Adicionei alguns sleep estratégicos para que o event loop fosse liberado para outras tasks quando o `rasa shell` era executado

- **Pull Request aberto:** [Yield event loop while receiving messages on rasa shell](https://github.com/RasaHQ/rasa/pull/4677)

#### Issue 2

- **Issue a ser resolvida:** [Rasa shell panics on CTRL + D](https://github.com/RasaHQ/rasa/issues/4632)

- **O que foi feito:** Investiguei a causa do problema e como consertá-lo, descobri que para fazer a issue, na verdade a contribuição deveria ser feita numa biblioteca mantida pelo próprio rasa, mas em outro repositório.

- **Pull Request aberto:** <Nenhum>

### João Pedro

#### Issue 1

- **Issue a ser resolvida:** [Rasa init shows traceback error on CTRL + C](https://github.com/RasaHQ/rasa/issues/4694)

- **O que foi feito:** Comecei a investigar a causa do problema.

- **Pull Request aberto:** [Added another logic value in one of the path ifs](https://github.com/RasaHQ/rasa/pull/4711)
