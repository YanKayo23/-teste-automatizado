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



As evidências demonstram os resultados obtidos durante a execução dos testes.

## 6. Problemas Encontrados

Durante os testes de regressão, foram identificados problemas no comportamento da plataforma ao utilizar o usuário `problem_user`.

O principal defeito encontrado ocorreu na etapa de checkout, quando o preenchimento do sobrenome modificava indevidamente o campo de nome.

Também foram observadas imagens de produtos repetidas e com proporções inadequadas na página de produtos.

O defeito relacionado ao preenchimento do nome foi documentado no GitHub, por meio da **Issue #1**.

## 7. Conclusão

A realização dos testes permitiu verificar o funcionamento das principais funcionalidades da plataforma SauceDemo.

Os testes iniciais com o usuário `standard_user` foram aprovados. Já nos testes de regressão com o usuário `problem_user`, foram identificados comportamentos inesperados, principalmente durante a finalização da compra.
