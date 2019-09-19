## Equipes

### Lucas Lermen e Lucas Penido

- **Issue a ser resolvida:** [Luis Schema Version incompatibility](https://github.com/RasaHQ/rasa/issues/1790)

- **O que foi feito:** Foi analisado o que poderia estar causando o problema citado na _issue_ e estudado a causa do mesmo. Percebeu-se que o erro se devia ao fato do rasa aceitar apenas as versões 2.x.x do luis. Quando o erro foi corrigido para a versão 3.x.x, a versão 4 do luis foi lançada e não houve tempo hábil para fazer as correções até o final da sprint.

- **Pull Request aberto:** Nenhum

### Luciana

- **Issue a ser resolvida:** [Silent failure when the number of intents is less than 2](https://github.com/RasaHQ/rasa/issues/4390)

- **O que foi feito:** Descobri como resolve a issue porém ainda preciso descobrir se a issue ainda existe na nova versão do Rasa

- **Pull Request aberto:** Nenhum

### Vinicius Lima

- **Issue a ser resolvida:** [Interactive Learning stores intent payload input messages](https://github.com/RasaHQ/rasa/issues/4038)

- **O que foi feito:** Resolvi a issue fazendo com que as intenções entradas diretamente no modo interactive do rasa fosse filtradas antes dos dados serem salvos no arquivo nlu.md

- **Pull Request aberto:** https://github.com/GCES-2-2019-Rasa/rasa/pull/1

### Ícaro Pires

#### Issue 1

- **Issue a ser resolvida:** [Missing dependency for running tests](https://github.com/RasaHQ/rasa/issues/4401)

- **O que foi feito:** Complementei a documentação e adicionei a dependência faltante.

- **Pull Request aberto:** https://github.com/RasaHQ/rasa/pull/4413

#### Issue 2 (WIP)

- **Issue a ser resolvida:** [Run tests in parallel](https://github.com/RasaHQ/rasa/issues/4402)

- **O que foi feito:** Consegui sincronizar as configurações do makefile com o pytest, consertei os problemas de rede nos testes e falta consertar o da extração dos modelos

- **Pull Request aberto:**
