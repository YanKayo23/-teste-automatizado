# -teste-automatizado
Testes automatizados no SauceDemo - Teste de Software

## Planejamento dos testes automatizados

| ID | Nome da gravação | O que o teste faz | Tipo | Verificação | Resultado esperado |
|---|---|---|---|---|---|
| TA-01 | Login válido | Realiza o login utilizando o usuário `standard_user` e a senha `secret_sauce`. | Positivo | Verifica se o título **Products** aparece. | O usuário consegue entrar no sistema e acessar a página de produtos. |
| TA-02 | Login inválido | Tenta realizar o login utilizando o usuário `standard_user` e uma senha incorreta. | Negativo | Verifica se aparece uma mensagem de erro. | O sistema não permite o acesso e informa que os dados estão incorretos. |
| TA-03 | Adicionar ao carrinho | Realiza o login e adiciona o produto Sauce Labs Backpack ao carrinho. | Positivo | Verifica se o ícone do carrinho apresenta o número 1. | O produto é adicionado corretamente ao carrinho. |
| TA-04 | Finalizar compra | Realiza o login, adiciona a mochila ao carrinho e segue as etapas para finalizar a compra. | Positivo | Verifica se aparece a mensagem **Thank you for your order!** | A compra é finalizada com sucesso e o sistema apresenta uma mensagem de confirmação. |
