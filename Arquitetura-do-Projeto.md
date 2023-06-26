# Arquitetura

## Arquitetura As-Is

O projeto adota uma arquitetura Layers (camadas) ou mais precisamente o estilo Client-Servidor. Cada camada desempenha um papel específico no funcionamento do sistema. As camadas principais são:
* Front-end
* Back-end

![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Back-end.drawio#R7V1dd6M2E%2F41uUwOEt%2BX2Xxst7vbps1uN%2Fve9ChGsUmw5WKcOP31r2QEBo1waAzEDuQiBwkhw8wzo9HMSDoyz6arjzGZT76ygEZH2AhWR%2Bb5EcaeZ%2FD%2FouI5rbCwm1aM4zBIq9Cm4jr8l8pK%2Bdx4GQZ0UWqYMBYl4bxcOWKzGR0lpToSx%2Byp3OyOReVfnZMxBRXXIxLB2h9hkEzkZ2VfIep%2FoeF4kv0ycvz0zi0ZPYxjtpzJ35uxGU3vTEnWjfzGxYQE7KlQZV4cmWcxY0l6NV2d0UhQNaNY%2Btxlxd38lWM6S%2Bo84FBj5I0s49Z2XcPwzWMXp108kmgp6SDfNHnOCMNfei4uBUVpfGR%2BuGOz5FreR7y8mJNROBt%2FY3NRYfCahNxmNES%2BlVbkxBOfLSqu2CJMQjbjVRG943c%2BTJJpJPtc05OK1xb95XQThRGbhiN5HZFbGn3IGXDGIsbf8HzNAv5YErOHnJui27swipRG4msuyTSMBG7%2FonFAZiT7yBSk608iUTgWrzripF5TAdJesuORxgldFaokLz5SNqVJ%2FMybyLsZLKTEIEuWnzb4Q7YpKydF8Dm2rCUS9eO88w37%2BYVEgB4Nvzjk4%2BO33z%2Bdf11ck%2Beb5yT4HB0jy28dErarQsLrFhJZ5RE2jfXfi2DhLe%2FWf%2FURI8q6HwJImrJHcpuTLqaL8N9imSUkKZS52qXFMg3CYjFio4ecSFJXFm43gFqrjFoO0RMb4tawNLi1HStruwtwgRozzfYxayiYNY0%2BY7YBHNmuAiQXqj%2FT0aDIchpQfgBDFhwKR9yuCGcTtji5XzSMJwAn5A5w2g1Ofq6HMgvU0IynCENAua3gCeqkkDNvNWBp%2F7HkKKrJRG%2BKJAsgKWL34SIhg2I6ADBBxWS%2FrWKyAZzmMQuWyTDOHQKcXA%2B%2FHZjo9%2BOHP%2F5aXdg3p%2F98%2Bvztx6ffxqfHCOBpFIXiiwc8HSCeOrWatHgaJnMHiCJlLufr5nJ%2BNg4WYdQejqDZNEzoDghSyFCMcMs9wRpPU6e6CdpOw1h3OJDCzh5CyhlmdwcMKWQo5pOtM580XszW8OQO07sDxpOqovR46lI%2FeQBPgid0FvDewtkd%2B40yfsVZxAdBAC%2F%2B1QlgluQgIJ8mOltAjaBhOCLRqXxsGgaB%2BJkPT5MwodccpuI3n2IyBxBrgC8OejlaoQtWmG2xBYZpdWyZijSNd8wWpLJFM%2FHolC3IBMSmwZhmGpVGt%2BzpYlOhUKRA14AsJut6VEMVkji5DMWLrnvhIDgVGTG8yOZ0ltaU76vqrYYWXL86L2QMX3fESXaT98oLP4uFc8EkoayysvgBy%2BSzQFlxReOQk12gLH1qFSY3heufhet1Z3lB9GQawnhLK9SeKqG1YMt4RLcxMG3HSTqmyZZ20mwUzN0K1JhGJAkfaektdLCTj16xkL9yDnBPAbil6vn0g%2BRTG%2FCCjlzDVeNjHojGp18NOuNoIs%2BFZnPRYFH90rZqZ%2FulvCR%2Bkfa4EbOcYDtInj1IXknyPFQSvLVptl3sTmzHLYreCUZWpfgZu4heZfj9RbmzupE7TTgZA3GpK3uWU6OzpmRPURim2YXsuX2SvY24FIQF%2FWdB2cjwiYX9ohyjEyMVvFyWjZIoG1WS%2FErZs2vKntvRmGeqQ5Xt%2B6%2BVPTjuaTpradzLJg3typ43yF5Xg5RVU1CcbgQlTwPOkf1K49DGL3TUkIBYhv53WhUQDAPUZD7vwhuGh7Dijl4Xzy0rVFPjDcNdelcxjCoGt81DCTkDlhrGEjKVwVm33MLXYEnVhY2ttYCJDjoXXiDS%2F8mCAoS9HyeehxUTTcebttx4Wtb4MIrStIS%2F14VRB7acBTmOAj5Ppxiwb%2BqyV7yNm6B5DMLIC8CgYO%2B8kgplgh3lC87qU8dXVvsgQ7vcB%2BtWqVlea9JZY41aBWW2UnoHer0dMfI8mfecMFfSVTsrJkNRTIaimAxFMRllxWQUFRMCikk%2FKm4H8n4DTJPhy4lN3mE%2BQRM4a573uU%2B6pItdHw5TbWUGVAADA2CMaUyiARhvCgzkaQyYjpEB5zYyq23ARrfYUFzSugSJrrEBXSiXMadPOvFdxCORTkSD5eqSkmQZV058C8wE5Kyc0KrDvvRY8n7tD0f2uehLpMpJVlVNrzXTpdYYmAe2ixxzu5wMIwOmPS8SFtNBlt9Ulk1fu%2FVCt9KcBe4rwk%2BSuAcUdJIRJnRi8EGsmAxhOln55WjSVoYXw0eVe1m0HTvKjYQMTK8MHR0rS3%2BOsQtcIg1Fj9RXPka5AFS%2BXe7RrXxm56BThc7sU0oEFABNOLWCTh4Uiu1%2BjuYkY8dRsYZ%2Fbtgpqcc7Jam6x3fcExcO2LaNtQsjYXpmg9j1h1F7B6WV5dgdntJC7TuLsakqLevwbPgDVzXIxLq5gaPzHJu4tckBgp7jzVS%2F9qxegkWd0ycCfmUsHlsKb60qCDRAchC11gYOdRRvkeDQIwt8K1yc5lxcpKl9iJ6VBnhVMRajTrMMEIJuUsAusfNsnzlVocq0gtUip6DT8oxwM4hT5gu7F17t1RF2IsGT25hfjZM1occhb0Fi2aThkRZmkBxgVLYBzPBxTUGMq0VM1qwbxxiCTtMiYnoj0fwPSLSWP7rcuxYFGu67kLHnKl0vr5fpUdqIxJtWg1i3Itamq2Zm7Ylgw9zAM7mxkB4ydDWKluEAmLYBo65i2BO4QDfhlzwUrjUaEhbPyFVx0w61zQCgdpYbOO4%2BAghmO0pw%2FB3QhEST9eZTqwETLRmXZhkThcW8b4cJDN14EhNfhGYZ06leuRS0ygCYzsyW%2FYAM9MX9mc5P2Qvj0WYSW92K0ye843OTiykJowFd3dk4%2B4Et6HbMsFUPLgNaujFo9gMt0Ov5fbEkcVgBluWCni6TyaBV2huzPMWDZtv7gBPoc82MnHQo%2BvtCxNniFoCB8ICMKu9dBTZs7QK5FtFR7V%2BVKAGYeK8uVhOsYayauep2Im3Px4p1PtbUU9Yb3thY3fupgjfdpnRj6MTsVVRC3Vmigil2t0yBrsK%2BqTJs1nK3dCwslR64%2FgTmuYlYz63RLWvMakdYyUbsDZ8wqmfK687nbJFNlc4nIvnUGwbZqJ530OiWQdUeHDk37w2DHLue06RbW1pzxm3fGGP6YAjSK7duk%2FhM6KaQOu3T7K7CpVVo0KITwxucGOu7FgzJGKZ%2BHxsLIqc9F4YJXRhbs3Uv%2BzZWWqr%2FuoJtHY%2BVOrdGQscsDkkbYux7gxinpq26GdVeCDH0pJRnIC1AAgsyDZDQanZk7QMooCdnu2YvQ6a%2FCr6Cex3PViv9PXprjgThiMsciQt5oI0PAsYg8dpBYC%2Fk3YJuqFry3htBx0Y9Nd2tJWdtW5%2BoY1tu5%2FWIcfWMrm69IVlcpt%2B7a7x4DgHWn5ZT4xgsUw%2BKXQ8sUPdzf%2B1pVrardtTOljNY3TS84RM9KtC9ZWdwvdo5%2FE3AlQXsWLvPcFuOvbMrm51%2B%2F%2FXxc%2FDxx%2Fj36Y%2B768ezYzg2fGHjcKY3ASN2v%2Fbh6e6MuWGYnhI9ZDp2lhfbcQabFkEwprJGUG9sB9sC7nq4Q0JbKRZ3gfnt3vv5cHxzuzL%2BIPP%2FnZu%2FZjLdC7Nhc1bSZg%2BcdE8cw82O%2BXvdaWWbw8my08qy8n8%2FrAyYJgBxjVshIp7nqjlZhaPgX3O8n9ofV0igvwqb5GWzQWyIylhSbM5H4clXcbgvr%2Fw%2F)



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

