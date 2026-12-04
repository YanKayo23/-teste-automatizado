[TA-03 Regressão.json](https://github.com/user-attachments/files/35844478/TA-03.Regressao.json)[TA-01_ regressão.json](https://github.com/user-attachments/files/35844472/TA-01_.regressao.json)[TA-04 Finalizar compra.json](https://github.com/user-attachments/files/35844457/TA-04.Finalizar.compra.json)[TA-03 Adicionar ao carrinho.json](https://github.com/user-attachments/files/35844450/TA-03.Adicionar.ao.carrinho.json)[TA-02 Login invalido.json](https://github.com/user-attachments/files/35844444/TA-02.Login.invalido.json)[TA-01_ Login.json](https://github.com/user-attachments/files/35844431/TA-01_.Login.json)# Testes de Software – SauceDemo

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

- <img width="1366" height="768" alt="TA-01 Login passou" src="https://github.com/user-attachments/assets/1421eb05-b1b3-4cc6-b25d-cf8df34db715" />
- [Uplo{
    "title": "TA-01: Login",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 22,
            "offsetX": 225.453125
        },
        {
            "type": "change",
            "value": "standard_user",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 29,
            "offsetX": 176.453125
        },
        {
            "type": "change",
            "value": "secret_sauce",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 21,
            "offsetX": 246.453125
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                "[data-test='title']",
                "xpath///*[@data-test=\"title\"]",
                "pierce/[data-test='title']",
                "text/Products"
            ]
        }
    ]
}
ading TA-01_ Login.json…]()


- <img width="1366" height="768" alt="TA-02 Login invalido passou" src="https://github.com/user-attachments/assets/26e7ac27-f41d-457d-ae54-0fddffc19fd4" />
- [Uploading TA-02 Login inval{
    "title": "TA-02 Login invalido",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 21,
            "offsetX": 279.453125
        },
        {
            "type": "change",
            "value": "standard_user",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 16,
            "offsetX": 166.453125
        },
        {
            "type": "change",
            "value": "Senha_errada",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 15,
            "offsetX": 286.453125
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "div.error-message-container"
                ],
                [
                    "xpath///*[@id=\"login_button_container\"]/div/form/div[3]"
                ],
                [
                    "pierce/div.error-message-container"
                ]
            ],
            "offsetY": 8,
            "offsetX": 508.453125
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                "div.error-message-container",
                "xpath///*[@id=\"login_button_container\"]/div/form/div[3]",
                "pierce/div.error-message-container"
            ]
        }
    ]
}
ido.json…]()


- <img width="1366" height="768" alt="TA-03 Adicionar ao carrinho passou" src="https://github.com/user-attachments/assets/009a5bbc-6bcd-4a2f-807d-d72bac05bd00" />
-[Uploading TA-03 Adic{
    "title": "TA-03 Adicionar ao carrinho",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 9,
            "offsetX": 260.453125
        },
        {
            "type": "change",
            "value": "standard_user",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 22,
            "offsetX": 206.453125
        },
        {
            "type": "change",
            "value": "secret_sauce",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 14,
            "offsetX": 270.453125
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "[data-test='add-to-cart-sauce-labs-backpack']",
                "xpath///*[@data-test=\"add-to-cart-sauce-labs-backpack\"]",
                "pierce/[data-test='add-to-cart-sauce-labs-backpack']"
            ],
            "offsetX": 49,
            "offsetY": 11
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                [
                    "aria/Cart, 1 items",
                    "aria/[role=\"generic\"]"
                ],
                "[data-test='shopping-cart-badge']",
                "xpath///*[@data-test=\"shopping-cart-badge\"]",
                "pierce/[data-test='shopping-cart-badge']"
            ]
        }
    ]
}
ionar ao carrinho.json…]()


- <img width="1366" height="768" alt="TA-04 Finalizar compra passou" src="https://github.com/user-attachments/assets/4488b76f-0ab6-4c21-8f5b-a0c9f08634ba" />
- [Uploading TA-{
    "title": "TA-04 Finalizar compra",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 27,
            "offsetX": 154.453125
        },
        {
            "type": "change",
            "value": "standard_user",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 6,
            "offsetX": 120.453125
        },
        {
            "type": "change",
            "value": "secret_sauce",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 32,
            "offsetX": 242.453125
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "[data-test='add-to-cart-sauce-labs-backpack']",
                "xpath///*[@data-test=\"add-to-cart-sauce-labs-backpack\"]",
                "pierce/[data-test='add-to-cart-sauce-labs-backpack']"
            ],
            "offsetX": 107,
            "offsetY": 13
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Cart, 1 items",
                "[data-test='shopping-cart-link']",
                "xpath///*[@data-test=\"shopping-cart-link\"]",
                "pierce/[data-test='shopping-cart-link']"
            ],
            "offsetX": 12,
            "offsetY": 12
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Checkout",
                "[data-test='checkout']",
                "xpath///*[@data-test=\"checkout\"]",
                "pierce/[data-test='checkout']",
                "text/Checkout"
            ],
            "offsetX": 428,
            "offsetY": 16
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/First Name",
                "[data-test='firstName']",
                "xpath///*[@data-test=\"firstName\"]",
                "pierce/[data-test='firstName']"
            ],
            "offsetX": 36.5,
            "offsetY": 23
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/First Name",
                "[data-test='firstName']",
                "xpath///*[@data-test=\"firstName\"]",
                "pierce/[data-test='firstName']"
            ],
            "value": "Ana"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Last Name",
                "[data-test='lastName']",
                "xpath///*[@data-test=\"lastName\"]",
                "pierce/[data-test='lastName']"
            ],
            "offsetX": 161.5,
            "offsetY": 22
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Last Name",
                "[data-test='lastName']",
                "xpath///*[@data-test=\"lastName\"]",
                "pierce/[data-test='lastName']"
            ],
            "value": "Silva"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Zip/Postal Code",
                "[data-test='postalCode']",
                "xpath///*[@data-test=\"postalCode\"]",
                "pierce/[data-test='postalCode']"
            ],
            "offsetX": 121.5,
            "offsetY": 19
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Zip/Postal Code",
                "[data-test='postalCode']",
                "xpath///*[@data-test=\"postalCode\"]",
                "pierce/[data-test='postalCode']"
            ],
            "value": "75460000"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Continue",
                "[data-test='continue']",
                "xpath///*[@data-test=\"continue\"]",
                "pierce/[data-test='continue']",
                "text/Continue"
            ],
            "offsetX": 103,
            "offsetY": 19
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Finish",
                "[data-test='finish']",
                "xpath///*[@data-test=\"finish\"]",
                "pierce/[data-test='finish']",
                "text/Finish"
            ],
            "offsetX": 413,
            "offsetY": 16
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                "aria/Thank you for your order!",
                "[data-test='complete-header']",
                "xpath///*[@data-test=\"complete-header\"]",
                "pierce/[data-test='complete-header']",
                "text/Thank you for"
            ]
        }
    ]
}
04 Finalizar compra.json…]()

- <img width="1366" height="768" alt="TA-01 regressao passou" src="https://github.com/user-attachments/assets/4743dcd2-4725-492e-aa12-86422db0dab1" />
- [Uploadin{
    "title": "TA-01: regressão",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 22,
            "offsetX": 225.453125
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Username",
                "[data-test='username']",
                "xpath///*[@data-test=\"username\"]",
                "pierce/[data-test='username']"
            ],
            "value": "problem_user"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 29,
            "offsetX": 176.453125
        },
        {
            "type": "change",
            "value": "secret_sauce",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 21,
            "offsetX": 246.453125
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                "[data-test='title']",
                "xpath///*[@data-test=\"title\"]",
                "pierce/[data-test='title']",
                "text/Products"
            ]
        }
    ]
}
g TA-01_ regressão.json…]()


- <img width="1366" height="768" alt="TA-03 regressao" src="https://github.com/user-attachments/assets/c5a126bf-f11b-4909-88a9-6b82697da6a9" />
-[Uploadin[TA-04 Regressao.json](https://github.com/user-attachments/files/35844506/TA-04.Regressao.json)g TA-03 Regressão.json…]()


- <img width="1366" height="768" alt="TA-04-regressao-falhou-bug-nome" src="https://github.com/user-attachments/assets/42d5f393-4fda-4bd1-9d55-d5c5c370c324" />

-{
    "title": "TA-04 Regressao",
    "steps": [
        {
            "type": "setViewport",
            "width": 857,
            "height": 679,
            "deviceScaleFactor": 1,
            "isMobile": false,
            "hasTouch": false,
            "isLandscape": false
        },
        {
            "type": "navigate",
            "url": "https://www.saucedemo.com/",
            "assertedEvents": [
                {
                    "type": "navigation",
                    "url": "https://www.saucedemo.com/",
                    "title": "Swag Labs"
                }
            ]
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Username"
                ],
                [
                    "[data-test='username']"
                ],
                [
                    "xpath///*[@data-test=\"username\"]"
                ],
                [
                    "pierce/[data-test='username']"
                ]
            ],
            "offsetY": 27,
            "offsetX": 154.453125
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Username",
                "[data-test='username']",
                "xpath///*[@data-test=\"username\"]"
            ],
            "value": "problem_user"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "offsetY": 6,
            "offsetX": 120.453125
        },
        {
            "type": "change",
            "value": "secret_sauce",
            "selectors": [
                [
                    "aria/Password"
                ],
                [
                    "[data-test='password']"
                ],
                [
                    "xpath///*[@data-test=\"password\"]"
                ],
                [
                    "pierce/[data-test='password']"
                ]
            ],
            "target": "main"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                [
                    "aria/Login[role=\"button\"]"
                ],
                [
                    "[data-test='login-button']"
                ],
                [
                    "xpath///*[@data-test=\"login-button\"]"
                ],
                [
                    "pierce/[data-test='login-button']"
                ],
                [
                    "text/Login"
                ]
            ],
            "offsetY": 32,
            "offsetX": 242.453125
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "[data-test='add-to-cart-sauce-labs-backpack']",
                "xpath///*[@data-test=\"add-to-cart-sauce-labs-backpack\"]",
                "pierce/[data-test='add-to-cart-sauce-labs-backpack']"
            ],
            "offsetX": 107,
            "offsetY": 13
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Cart, 1 items",
                "[data-test='shopping-cart-link']",
                "xpath///*[@data-test=\"shopping-cart-link\"]",
                "pierce/[data-test='shopping-cart-link']"
            ],
            "offsetX": 12,
            "offsetY": 12
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Checkout",
                "[data-test='checkout']",
                "xpath///*[@data-test=\"checkout\"]",
                "pierce/[data-test='checkout']",
                "text/Checkout"
            ],
            "offsetX": 428,
            "offsetY": 16
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/First Name",
                "[data-test='firstName']",
                "xpath///*[@data-test=\"firstName\"]",
                "pierce/[data-test='firstName']"
            ],
            "offsetX": 36.5,
            "offsetY": 23
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/First Name",
                "[data-test='firstName']",
                "xpath///*[@data-test=\"firstName\"]",
                "pierce/[data-test='firstName']"
            ],
            "value": "Ana"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Last Name",
                "[data-test='lastName']",
                "xpath///*[@data-test=\"lastName\"]",
                "pierce/[data-test='lastName']"
            ],
            "offsetX": 161.5,
            "offsetY": 22
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Last Name",
                "[data-test='lastName']",
                "xpath///*[@data-test=\"lastName\"]",
                "pierce/[data-test='lastName']"
            ],
            "value": "Silva"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Zip/Postal Code",
                "[data-test='postalCode']",
                "xpath///*[@data-test=\"postalCode\"]",
                "pierce/[data-test='postalCode']"
            ],
            "offsetX": 121.5,
            "offsetY": 19
        },
        {
            "type": "change",
            "target": "main",
            "selectors": [
                "aria/Zip/Postal Code",
                "[data-test='postalCode']",
                "xpath///*[@data-test=\"postalCode\"]",
                "pierce/[data-test='postalCode']"
            ],
            "value": "75460000"
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Continue",
                "[data-test='continue']",
                "xpath///*[@data-test=\"continue\"]",
                "pierce/[data-test='continue']",
                "text/Continue"
            ],
            "offsetX": 103,
            "offsetY": 19
        },
        {
            "type": "click",
            "target": "main",
            "selectors": [
                "aria/Finish",
                "[data-test='finish']",
                "xpath///*[@data-test=\"finish\"]",
                "pierce/[data-test='finish']",
                "text/Finish"
            ],
            "offsetX": 413,
            "offsetY": 16
        },
        {
            "type": "waitForElement",
            "target": "main",
            "selectors": [
                "aria/Thank you for your order!",
                "[data-test='complete-header']",
                "xpath///*[@data-test=\"complete-header\"]",
                "pierce/[data-test='complete-header']",
                "text/Thank you for"
            ]
        }
    ]
}


As evidências demonstram os resultados obtidos durante a execução dos testes.

## 6. Problemas Encontrados

Durante os testes de regressão, foram identificados problemas no comportamento da plataforma ao utilizar o usuário `problem_user`.

O principal defeito encontrado ocorreu na etapa de checkout, quando o preenchimento do sobrenome modificava indevidamente o campo de nome.

Também foram observadas imagens de produtos repetidas e com proporções inadequadas na página de produtos.

O defeito relacionado ao preenchimento do nome foi documentado no GitHub, por meio da **Issue #1**.

## 7. Conclusão

A realização dos testes permitiu verificar o funcionamento das principais funcionalidades da plataforma SauceDemo.

Os testes iniciais com o usuário `standard_user` foram aprovados. Já nos testes de regressão com o usuário `problem_user`, foram identificados comportamentos inesperados, principalmente durante a finalização da compra.
