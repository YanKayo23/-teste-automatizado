## 1. Objetivo do Projeto

Este projeto tem como objetivo realizar testes de software na plataforma **SauceDemo**, verificando o funcionamento de suas principais funcionalidades, identificando possíveis defeitos e registrando evidências dos testes realizados.

Foram realizados testes funcionais utilizando diferentes usuários, além de testes de regressão para verificar o comportamento do sistema diante de possíveis falhas.

## 2. Ferramentas Utilizadas

- **SauceDemo:** plataforma utilizada para a realização dos testes.
- **Selenium IDE (Recorder):** ferramenta utilizada para gravar e executar os testes automatizados.
- **GitHub:** utilizado para armazenar o projeto, documentar os testes e registrar os defeitos encontrados.
- **Google Chrome:** navegador utilizado durante a execução dos testes.

## 3. Casos de Teste

Foram realizados quatro casos de teste utilizando o usuário `standard_user`.

| Teste | Funcionalidade | Resultado |
|---|---|---|
| TA-01 | Login no sistema | Aprovado |
| TA-02 | Login com dados inválidos | Aprovado |
| TA-03 | Adicionar produto ao carrinho | Aprovado |
| TA-04 | Finalizar compra | Aprovado |

## 4. Testes de Regressão

Após os testes iniciais, foram executados testes de regressão utilizando o usuário `problem_user`, com o objetivo de verificar se as funcionalidades continuavam funcionando corretamente.

| Teste | Funcionalidade | Resultado |
|---|---|---|
| TA-01 Regressão | Login no sistema | Aprovado |
| TA-03 Regressão | Adicionar produto ao carrinho | Aprovado |
| TA-04 Regressão | Finalizar compra | Reprovado |

O TA-04 apresentou um defeito durante o preenchimento dos dados de checkout. Ao inserir o sobrenome, o campo de nome era alterado incorretamente, permanecendo apenas com a letra "A". O campo de sobrenome continuava vazio, impedindo a finalização da compra.

## 5. Evidências dos Testes

As evidências foram registradas por meio de capturas de tela e arquivos JSON exportados pelo Recorder.

Principais arquivos:

### TA-01 – Login

![TA-01 Login aprovado](<evidencias/TA-01 Login passou.png>)

[Gravação TA-01 – Login](<gravacoes/TA-01_ Login.json>)

### TA-01 – Regressão

![TA-01 Regressão aprovada](<evidencias/TA-01 regressao passou.png>)

[Gravação TA-01 – Regressão](<gravacoes/TA-01_regressão.json>)

### TA-02 – Login inválido

![TA-02 Login inválido aprovado](<evidencias/TA-02 Login invalido passou.png>)

[Gravação TA-02 – Login inválido](<gravacoes/TA-02 Login invalido.json>)

### TA-03 – Adicionar ao carrinho

![TA-03 Adicionar ao carrinho aprovado](<evidencias/TA-03 Adicionar ao carrinho passou.png>)

[Gravação TA-03 – Adicionar ao carrinho](<gravacoes/TA-03 Adicionar ao carrinho.json>)

### TA-03 – Regressão

![TA-03 Regressão](<evidencias/TA-03 regressao.png>)

[Gravação TA-03 – Regressão](<gravacoes/TA-03 Regressão.json>)

### TA-04 – Finalizar compra

![TA-04 Finalizar compra aprovada](<evidencias/TA-04 Finalizar compra passou.png>)

[Gravação TA-04 – Finalizar compra](<gravacoes/TA-04 Finalizar compra.json>)

### TA-04 – Regressão

![TA-04 Regressão com defeito](<evidencias/TA-04-regressao-falhou-bug-nome.png>)

[Gravação TA-04 – Regressão](<gravacoes/TA-04 Regressao.json>)

### Vídeo de execução dos testes

Demonstração da execução dos quatro testes automatizados utilizando o usuário `standard_user`.

[Assistir ao vídeo de execução dos testes](evidencias/reproducao-standard-user.mp4)

As evidências demonstram os resultados obtidos durante a execução dos testes.

## 6. Problemas Encontrados

Durante os testes de regressão, foram identificados problemas no comportamento da plataforma ao utilizar o usuário `problem_user`.

O principal defeito encontrado ocorreu na etapa de checkout, quando o preenchimento do sobrenome modificava indevidamente o campo de nome.

Também foram observadas imagens de produtos repetidas e com proporções inadequadas na página de produtos.

O defeito relacionado ao preenchimento do nome foi documentado no GitHub, por meio da **Issue #1**.

## 7. Conclusão

A realização dos testes permitiu verificar o funcionamento das principais funcionalidades da plataforma SauceDemo.

Os testes iniciais com o usuário `standard_user` foram aprovados. Já nos testes de regressão com o usuário `problem_user`, foram identificados comportamentos inesperados, principalmente durante a finalização da compra.
