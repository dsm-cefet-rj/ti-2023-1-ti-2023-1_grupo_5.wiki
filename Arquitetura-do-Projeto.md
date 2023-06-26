# Arquitetura

## Arquitetura As-Is

O projeto adota uma arquitetura Layers (camadas) ou mais precisamente o estilo Client-Servidor. Cada camada desempenha um papel específico no funcionamento do sistema. As camadas principais são:
* Front-end
* Back-end

![image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_5/assets/104699228/711c513f-1ce7-4305-a667-803973055ed0)


https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Back-end.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1AbXZYXIiNBl9euLxmCqLXdBiBtvoYu_t%26export%3Ddownload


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

![image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_5/assets/104699228/5798c770-daa3-4147-8df9-3b3f609a0f32)


https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=C%C3%B3pia%20do%20Back-end.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1APaAzU1UqItJCZMpgO6ytsPl6N_y4jiA%26export%3Ddownload

Nova responsabilidade
|Componente | Responsabilidade                                                                                 |
| --- | ---                                                                                                    | 
| Controllers | Módulo responsável por interagir com os arquivos de modelo da aplicação                        |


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

