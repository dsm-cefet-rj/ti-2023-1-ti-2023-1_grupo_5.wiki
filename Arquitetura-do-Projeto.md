# Arquitetura

## Arquitetura As-Is

O projeto adota uma arquitetura Layers (camadas) ou mais precisamente o estilo Client-Servidor. Cada camada desempenha um papel específico no funcionamento do sistema. As camadas principais são:
* Front-end
* Back-end

https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Back-end.drawio#R7V1dd6M2E%2F41uUwOEt%2BX2Xxst7vbps1uN%2Fve9ChGsUmw5WKcOP31r2QEBo1waAzEDuQiBwkhw8wzo9HMSDoyz6arjzGZT76ygEZH2AhWR%2Bb5EcaeZ%2FD%2FouI5rbA8K60Yx2GQVqFNxXX4L5WV8rnxMgzootQwYSxKwnm5csRmMzpKSnUkjtlTudkdi8q%2FOidjCiquRySCtT%2FCIJnIz8Lupv4XGo4n2S8jx0%2Fv3JLRwzhmy5n8vRmb0fTOlGTdyG9cTEjAngpV5sWReRYzlqRX09UZjQRVM4qlz11W3M1fOaazpM4DDjVG3sgybm3XNQzfPHZx2sUjiZaSDvJNk%2BeMMPyl5%2BJSUJTGR%2BaHOzZLruV9xMuLORmFs%2FE3NhcVBq9JyG1GQ%2BRbaUVOPPHZouKKLcIkZDNeFdE7fufDJJlGss81Pal4bdFfTjdRGLFpOJLXEbml0YecAWcsYvwNz9cs4I8lMXvIuSm6vQujSGkkvuaSTMNI4PYvGgdkRrKPTEG6%2FiQShWPxqiNO6jUVIO0lOx5pnNBVoUry4iNlU5rEz7yJvJvBQkoMsmT5aYM%2FZJuyclIEn2PLWiJRP84737CfX0gE6NHwi0M%2BPn77%2FdP518U1eb55ToLP0TGy%2FNYhYbsqJLxuIZFVHmHTWP%2B9CBbe8m79Vx8xoqz7IYCkKXsktznpYroI%2Fy2WWUKSQpmrXVos0yAsFiM2esiJJHVl4XYDqLXKqOUQPbEhbg1Lg1vbsbK2uwAXqDHTbB%2BzhoJZ0%2BgzZhvAke0qQHKh%2BjMdDYospwHlBzBkwaFwxO2KcDZhi5P7RcN4AnBC7gCn3eDk53oos0ANzXiKMASU2wqeoE4KOfNWA5b2H0uOoppM9KZIsgCSInYfLhIyKKYDABNUTPbbKiYbwGkes2CZDOPcIcDJ9fDbgYl%2BP37446%2FVhX1z%2Bs%2Bnz99%2BfPptfHqMAJ5GUSi%2BeMDTAeKpU6tJi6dhMneAKFLmcr5uLudn42ARRu3hCJpNw4TugCCFDMUIt9wTrPE0daqboO00jHWHAyns7CGknGF2d8CQQoZiPtk680njxWwNT%2B4wvTtgPKkqSo%2BnLvWTB%2FAkeEJnAe8tnN2x3yjjV5xFfBAE8OJfnQBmSQ4C8mmiswXUCBqGIxKdysemYRCIn%2FnwNAkTes1hKn7zKSZzALEG%2BOKgl6MVumCF2RZbYJhWx5apSNN4x2xBKls0E49O2YJMQGwajGmmUWl0y54uNhUKRQp0Dchisq5HNVQhiZPLULzouhcOglOREcOLbE5naU35vqreamjB9avzQsbwdUecZDd5r7zws1g4F0wSyiorix%2BwTD4LlBVXNA452QXK0qdWYXJTuP5ZuF53lhdET6YhjLe0Qu2pEloLtoxHdBsD03acpGOabGknzUbB3K1AjWlEkvCRlt5CBzv56BUL%2BSvnAPcUgFuqnk8%2FSD61AS%2FoyDVcNT7mgWh8%2BtWgM44m8lxoNhcNFtUvbat2tl%2FKS%2BIXaY8bMcsJtoPk2YPklSTPQyXBW5tm28XuxHbcouidYGRVip%2Bxi%2BhVht9flDurG7nThJMxEJe6smc5NTprSvYUhWGaXcie2yfZ24hLQVjQfxaUjQyfWNgvyjE6MVLBy2XZKImyUSXJr5Q9u6bsuR2NeaY6VNm%2B%2F1rZg%2BOeprOWxr1s0tCu7HmD7HU1SFk1BcXpRlDyNOAc2a80Dm38QkcNCYhl6H%2BnVQHBMEBN5vMuvGF4CCvu6HXx3LJCNTXeMNyldxXDqGJw2zyUkDNgqWEsIVMZnHXLLXwNllRd2NhaC5jooHPhBSL9nywoQNj7ceJ5WDHRdLxpy42nZY0PoyhNS%2Fh7XRh1YMtZkOMo4PN0igH7pi57xdu4CZrHIIy8AAwK9s4rqVAm2FG%2B4Kw%2BdXxltQ8ytMt9sG6VmuW1Jp011qhVUGYrpXeg19sRI8%2BTec8JcyVdtbNiMhTFZCiKyVAUk1FWTEZRMSGgmPSj4nYg7zfANBm%2BnNjkHeYTNIGz5nmf%2B6RLutj14TDVVmZABTAwAMaYxiQagPGmwECexoDpGBlwbiOz2gZsdIsNxSWtS5DoGhvQhXIZc%2FqkE99FPBLpRDRYri4pSZZx5cS3wExAzsoJrTrsS48l79f%2BcGSfi75EqpxkVdX0WjNdao2BeWC7yDG3y8kwMmDa8yJhMR1k%2BU1l2fS1Wy90K81Z4L4i%2FCSJe0BBJxlhQicGH8SKyRCmk5VfjiZtZXgxfFS5l0XbsaPcSMjA9MrQ0bGy9OcYu8Al0lD0SH3lY5QLQOXb5R7dymd2DjpV6Mw%2BpURAAdCEUyvo5EGh2O7naE4ydhwVa%2Fjnhp2SerxTkqp7fMc9ceGAbdtYuzASpmc2iF1%2FGLV3UFpZjt3hKS3UvrMYm6rSsg7Phj9wVYNMrJsbODrPsYlbmxwg6DneTPVrz%2BolWNQ5fSLgV8bisaXw1qqCQAMkB1FrbeBQR%2FEWCQ49ssC3wsVpzsVFmtqH6FlpgFcVYzHqNMsAIegmBewSO8%2F2mVMVqkwrWC1yCjotzwg3gzhlvrB74dVeHWEnEjy5jfnVOFkTehzyFiSWTRoeaWEGyQFGZRvADB%2FXFMS4WsRkzbpxjCHoNC0ipjcSzf%2BARGv5o8u9a1Gg4b4LGXuu0vXyepkepY1IvGk1iHUrYm26ambWngg2zA08kxsL6SFDV6NoGQ6AaRsw6iqGPYELdBN%2ByUPhWqMhYfGMXBU37VDbDABqZ7mB4%2B4jgGC2owTH3wFNSDRZbz61GjDRknFpljFRWMz7dpjA0I0nMfFFaJYxneqVS0GrDIDpzGzZD8hAX9yf6fyUvTAebSax1a04fcI7Pje5mJIwGtDVnY2zH9iCbscMW%2FXgMqClG4NmP9ACvZ7fF0sShxVgWS7o6TKZDFqlvTHLUzxotr0POIE%2B18zISYeivy9EnC1uARgID8io8t5VYMPWLpBrER3V%2FlWJEoCJ9%2BpiNcEaxqqZq24n0vZ8rFjnY009Zb3hjY3VvZ8qeNNtSjeGTsxeRSXUnSUqmGJ3yxToKuybKsNmLXdLx8JS6YHrT2Cem4j13BrdssasdoSVbMTe8Amjeqa87nzOFtlU6Xwikk%2B9YZCN6nkHjW4ZVO3BkXPz3jDIses5Tbq1pTVn3PaNMaYPhiC9cus2ic%2BEbgqp0z7N7ipcWoUGLToxvMGJsb5rwZCMYer3sbEgctpzYZjQhbE1W%2Feyb2OlpfqvK9jW8Vipc2skdMzikLQhxr43iHFq2qqbUe2FEENPSnkG0gIksCDTAAmtZkfWPoACenK2a%2FYyZPqr4Cu41%2FFstdLfo7fmSBCOuMyRuJAH2vggYAwSrx0E9kLeLeiGqiXvvRF0bNRT091acta29Yk6tuV2Xo8YV8%2Fo6tYbksVl%2Br27xovnEGD9aTk1jsEy9aDY9cACdT%2F3155mZbtqR%2B1sOYPVTcMbPtGjAt1bdgbXq53D3wRcWcCOtfsMt%2BXYO7uy2en3Xx8%2FBx9%2FjH%2Bf%2Fri7fjw7hmPDFzYOZ3oTMGL3ax%2Be7s6YG4bpKdFDpmNnebEdZ7BpEQRjKmsE9cZ2sC3groc7JLSVYnEXmN%2FuvZ8Pxze3K%2BMPMv%2FfuflrJtO9MBs2ZyVt9sBJ98Qx3OyYv9edVrY5nCw7rSwr%2F%2FfDyoBpAhDXuBUi4nmumpNVOAr%2BNcf7qf1xhQT6q7BJXjYbxIaojCXF5nwUnnwVh%2Fvyyv8D



A descrição das responsabilidades dos componentes está descrita na tabela abaixo:

| Componente | Responsabilidades                                                                         |
| --- | ---                                                                                              |
| Pages | Contém o código responsável pela estrutura e funcionabilidade das páginas da aplicação.        |
| Components | Contém os elementos base que compõem diferentes páginas em torno da aplicação.            |
| ReduxFeatures | Gerenciamento de estados no front-end através da biblioteca Redux.                     |
| Models | Contém a configuração de diferentes categorias formadas no banco de dados utilizado (MongoDB) |
| Routes | Onde ocorre definição das rotas utilizadas na comunicação da aplicação                        |
| Database | Responsável pela conexão da aplicação com o banco de dados (MongoDB)                        |


## Padrões de Software Utilizados
* Decorator: Presente na criação do carrinho de compras.
* Singleton: Foi encontrado no front-end. É a utilização de apenas um store para a aplicação.

##  Arquitetura To - Be

Acreditamos que a arquitetura usada no projeto está adequada, e não sugerimos alterações nessa parte.

## Padrões de Software Sugeridos:
* Observer:  Apesar de não ter esse tipo de funcionalidade, seria interessante quando diferentes partes do sistema de vendas estiver ciente das alterações em um objeto específico. Por exemplo, quando uma compra de um determinado produto é registrado, várias partes do sistema podem precisar ser notificadas, como o estoque, o departamento de envio, o departamento financeiro. Ou quando, para o mesmo exemplo, e o estoque atingir 20% de sua capacidade, aparecer uma mensagem alertando ao lojista sobre a baixa capacidade. 

* Strategy: Embora não exista tal funcionalidade, seria útil para lidar com diferentes estratégias de cálculo de preços, descontos ou impostos, que variam dependendo da região.

## Táticas arquiteturais

### Propostas de Segurança do Projeto
 Proteção contra Ataques de força bruta: No estado atual a aplicação se encontra sem meios efetivos de evitar um ataque de força bruta, entre possíveis melhorias que poderiam ser aplicadas estão:

* Impor o uso de diferentes tipos de caracteres ao registrar uma senha:
No estado atual, é possível registrar senhas compostas, por exemplo, apenas de números ou caracteres em caixa baixa, senhas com menor variação de caracteres sofrem maiores riscos de proteção.

* Autenticação de usuário real:
A imposição de tal tipo de autenticação, como por exemplo, em CAPTCHAs, aumenta a proteção da aplicação contra ataques de bots.

* Bloqueio de login após múltiplas tentativas:
A possibilidade de um usuário poder tentar se logar um número irrestrito de vezes em um curto período de tempo facilita o uso de ataques de força bruta para acessar uma conta registrada, bloquear o login por um certo período de tempo após um número de tentativas pode ajudar a proteger contra esse tipo de ataque.



## Propostas de Performance do Projeto:
* **Padronização de linguagem:** Ao analisarmos o projeto podemos notar que foram utilizadas o js e jsx, ao utilizar os dois no mesmo projeto pode gerar uma certa confusão entre os desenvolvedores, acarretando em ambiguidades ou atrasos no projeto.

* **Remoção de código obsoleto:** Atualmente, existem pastas e arquivos que se tornaram obsoletos para a aplicação durante o desenvolvimento do projeto. A remoção destes se torna então crucial para uma organização própria da arquitetura.

* **Controllers:** No back-end desempenhariam a função de consultar ou alterar os dados necessários e retornar um resultado por meio de uma resposta adequadamente formatada.

