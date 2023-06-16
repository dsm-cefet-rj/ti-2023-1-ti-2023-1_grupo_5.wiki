# Arquitetura

## Arquitetura "as-is"

O projeto adota uma arquitetura Layers (camadas) ou mais precisamente o estilo Client-Servidor. Cada camada desempenha um papel específico no funcionamento do sistema. As camadas principais são:
* Front-end
* Back-end

![image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_5/assets/104699228/084cfacf-fc6d-42fe-9d18-613fc8e5985a)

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

## Sugestões de Arquitetura:
* **Padronização de linguagem:** Ao analisarmos o projeto podemos notar que foram utilizadas o js e jsx, ao utilizar os dois no mesmo projeto pode gerar uma certa confusão entre os desenvolvedores, acarretando em ambiguidades ou atrasos no projeto.
* **Implementação das autenticações:** Podemos notar que ate o presente momento as autenticações ainda não foram implementadas logo, o web site está totalmente desprotegido.
