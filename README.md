
# Atividade 2: Teste Automatizado no Navegador

**Aluno** [Yan Kayo Dias da Cruz]

**Usuários do GitHub:** @YanKayo23

**Curso:** Bacharelado em Sistemas de Informação, 8º período

**Disciplina:** Teste de Software

**Ferramenta:** Gravador (Recorder) do Google Chrome

**Sistema testado:** [SauceDemo](https://www.saucedemo.com/)

**Data da execução:** [03/12/2026]

## 1. Objetivo do Projeto

Este projeto tem como objetivo realizar testes automatizados na plataforma **SauceDemo**, verificando o funcionamento de suas principais funcionalidades, identificando possíveis defeitos e registrando evidências dos testes realizados.

Foram realizados testes funcionais utilizando diferentes usuários, além de testes de regressão para verificar o comportamento do sistema diante de possíveis falhas.

## 2. Ferramentas Utilizadas

- **SauceDemo:** plataforma utilizada para a realização dos testes.
- **Chrome Recorder:** ferramenta utilizada para gravar, executar e verificar os testes automatizados.
- **GitHub:** utilizado para armazenar o projeto, documentar os testes e registrar os defeitos encontrados.
- **Google Chrome:** navegador utilizado durante a execução dos testes.
- **YouTube:** utilizado para disponibilizar o vídeo de reprodução dos testes.

## 3. Classificação do Teste

| Critério | Rótulo | Justificativa |
|---|---|---|
| Nível | Sistema | O sistema completo é testado pelo navegador, simulando a utilização por um usuário real. |
| Objetivo | Funcional | Verifica o funcionamento das funcionalidades de login, carrinho e finalização da compra. |
| Visão do código | Caixa-preta | Os testes são realizados sem acesso ao código-fonte do sistema. |
| Execução | Dinâmico | O sistema é executado durante a realização dos testes. |
| Modo | Automatizado | O Recorder executa os passos gravados e realiza as verificações automaticamente. |
| Motivo | Teste novo e regressão | Os testes são criados inicialmente e depois reproduzidos com outro usuário para identificar possíveis defeitos. |

## 4. Casos de Teste Automatizados

Foram realizados quatro casos de teste utilizando o usuário `standard_user`.

| ID | Funcionalidade | Verificação (resultado esperado) | Arquivo |
|---|---|---|---|
| TA-01 | Login válido | O título Products deve aparecer na página de produtos. | [JSON](<gravacoes/TA-01_ Login.json>) |
| TA-02 | Login inválido | Uma mensagem de erro deve aparecer na tela de login. | [JSON](<gravacoes/TA-02 Login invalido.json>) |
| TA-03 | Adicionar ao carrinho | O ícone do carrinho deve apresentar o número 1. | [JSON](<gravacoes/TA-03 Adicionar ao carrinho.json>) |
| TA-04 | Finalizar compra | A mensagem Thank you for your order! deve aparecer. | [JSON](<gravacoes/TA-04 Finalizar compra.json>) |

## 5. Resultados e Testes de Regressão

Após os testes iniciais, foram executados testes de regressão utilizando o usuário `problem_user`, com o objetivo de verificar se as funcionalidades continuavam funcionando corretamente.

| Teste | standard_user | problem_user | Observação |
|---|---|---|---|
| TA-01 | Passou | Passou | Login realizado com sucesso. |
| TA-02 | Passou | Não se aplica | A mensagem de erro foi exibida corretamente. |
| TA-03 | Passou | Passou | Produto adicionado ao carrinho. |
| TA-04 | Passou | Falhou | Defeito no preenchimento do sobrenome durante o checkout. |

O TA-04 apresentou um defeito durante o preenchimento dos dados de checkout. Ao inserir o sobrenome, o campo de nome era alterado incorretamente, permanecendo apenas com a letra "A". O campo de sobrenome continuava vazio, impedindo a finalização da compra.

O TA-02 não foi repetido com o usuário `problem_user`, pois já utiliza uma senha incorreta propositalmente.

## 6. Evidências dos Testes

As evidências foram registradas por meio de capturas de tela e arquivos JSON exportados pelo Recorder.

### TA-01 – Login válido

![TA-01 Login aprovado](<evidencias/TA-01 Login passou.png>)

[Gravação TA-01 – Login](<gravacoes/TA-01_ Login.json>)

### TA-01 – Regressão

![TA-01 Regressão aprovada](<evidencias/TA-01 regressao passou.png>)

[Gravação TA-01 – Regressão](<gravacoes/TA-01_ regressão.json>)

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

O vídeo foi disponibilizado no YouTube como não listado, devido ao tamanho do arquivo.

[Assistir ao vídeo de execução dos testes no YouTube](https://youtu.be/Ik3eifq0-Fg)

As evidências demonstram os resultados obtidos durante a execução dos testes.

## 7. Problemas Encontrados

Durante os testes de regressão, foram identificados problemas no comportamento da plataforma ao utilizar o usuário `problem_user`.

O principal defeito encontrado ocorreu na etapa de checkout, quando o preenchimento do sobrenome modificava indevidamente o campo de nome, impedindo a finalização da compra.

Também foram observadas imagens de produtos repetidas e com proporções inadequadas na página de produtos.

O defeito relacionado ao preenchimento do nome foi documentado no GitHub por meio da Issue #1.

**Relatório do defeito:**

[Issue #1 – Falha no preenchimento do sobrenome com o problem_user](https://github.com/YanKayo23/-teste-automatizado/issues/1)

**Gravação relacionada ao defeito:**

[TA-04 – Regressão](<gravacoes/TA-04 Regressao.json>)

## 8. Como Reproduzir os Testes

1. Abra o Google Chrome.
2. Acesse https://www.saucedemo.com/.
3. Abra as Ferramentas do desenvolvedor pressionando F12 ou Ctrl + Shift + I.
4. Abra o painel Recorder.
5. Clique na opção Import.
6. Selecione um dos arquivos JSON disponíveis na pasta gravacoes deste repositório.
7. Certifique-se de que o sistema esteja na tela de login e que o carrinho esteja vazio.
8. Clique em Replay para executar o teste automaticamente.
9. Observe os resultados e as verificações realizadas pelo Recorder.

## 9. Respostas às Perguntas para Refletir

### 1. O que mudou entre a atividade anterior e esta na classificação do teste? O que continuou igual?

O modo de execução mudou de manual para automatizado. Os testes continuaram sendo funcionais, dinâmicos, de caixa-preta e no nível de sistema. Nesta atividade também foram realizados testes de regressão.

### 2. Por que um teste automatizado precisa de uma verificação? O que aconteceria sem ela?

A verificação é necessária para conferir se o resultado esperado foi alcançado. Sem ela, a ferramenta apenas repetiria os passos gravados, sem conseguir confirmar automaticamente se o resultado obtido estava correto.

### 3. Qual teste falhou com o problem_user, e em qual passo? Algum defeito que vocês conhecem do problem_user não foi percebido pela automação? Por quê?

O teste TA-04 apresentou uma falha durante a etapa de checkout, relacionada ao preenchimento do sobrenome. Ao inserir o sobrenome, o campo de nome foi alterado incorretamente e o campo de sobrenome permaneceu vazio, impedindo a finalização da compra.

Também foram observados problemas nas imagens dos produtos, como imagens repetidas e desproporcionais. Esses problemas não foram detectados pela automação porque as verificações utilizadas não avaliavam o conteúdo visual das imagens.

### 4. Em que situações vale a pena automatizar um teste, e em quais o teste manual é melhor? Dê um exemplo de cada.

Vale a pena automatizar testes repetitivos, principalmente aqueles que precisam ser executados após atualizações do sistema. Um exemplo é verificar se o login continua funcionando após uma nova versão.

O teste manual é mais adequado para situações que exigem observação humana e avaliação visual. Um exemplo é verificar se as imagens dos produtos estão corretas e possuem proporções adequadas.

### 5. Se a loja ganhasse uma versão nova toda semana, como os arquivos JSON que vocês criaram ajudariam a equipe?

Os arquivos JSON permitiriam importar e reproduzir os mesmos testes automatizados a cada nova versão da loja. Dessa forma, a equipe economizaria tempo, evitaria a repetição manual dos procedimentos e conseguiria identificar possíveis defeitos de regressão.

## 10. Conclusão

A realização dos testes permitiu verificar o funcionamento das principais funcionalidades da plataforma SauceDemo e compreender a importância da automação nos testes de software.

Os quatro testes iniciais com o usuário `standard_user` foram aprovados. Já nos testes de regressão com o usuário `problem_user`, foram identificados comportamentos inesperados, principalmente durante a finalização da compra.

A utilização do Chrome Recorder demonstrou como a automação pode facilitar a execução de testes repetitivos, auxiliar na identificação de defeitos e contribuir para a qualidade do software.

O armazenamento das gravações, evidências e relatórios no GitHub permite que os testes sejam reproduzidos e consultados posteriormente.
