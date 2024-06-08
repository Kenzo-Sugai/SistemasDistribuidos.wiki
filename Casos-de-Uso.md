## Diagrama + Especificações
<img src="https://github.com/Kenzo-Sugai/SistemasDistribuidos/assets/37374749/0ea2dd5a-35ff-44ec-9f86-8ca806e97ff9" width="700" height="600">


## UC_01 | Visualizar Produto
| Campo          | Descrição                                                      |
|----------------|----------------------------------------------------------------|
| **UC - 01**    | **Visualizar Produtos**                                        |
| **Ator Principal** | Usuário                                                      |
| **Pré-condições**  | Usuário precisa estar online no sistema com um identificador único. |
| **Pós-condições**  | Usuário tem suas credenciais verificadas                                                   |
| **Fluxo Principal** | 1. O Usuário entra no sistema com um identificador único.    |
|                | 2. O sistema exibe as ações que o usuário pode realizar.       |
|                | 3. O usuário seleciona a opção Visualizar Produtos.            |
|                | 4. O sistema exibe os produtos esgotados e disponíveis da loja.|
|                | 5. O sistema verifica as credenciais do usuário.               |



## UC_02 | Adicionar Produto ao Carrinho
| Campo          | Descrição                                                      |
|----------------|----------------------------------------------------------------|
| **UC - 02**    | **Adicionar Produto ao Carrinho**                              |
| **Ator Principal** | Usuário                                                      |
| **Pré-Condições**  | O produto precisa estar com estoque maior que zero.       |
|                | A quantidade de produtos escolhida pelo usuário precisa ser menor ou igual do que a quantidade disponível. |
|**Pós-Condições** | O carrinho é atualizado com o identificador do produto e sua quantidade.|
| **Fluxo Principal** | 1. O usuário entra no sistema com um identificador único.    |
|                | 2. O sistema exibe as ações que o usuário pode realizar.       |
|                | 3. O usuário seleciona a opção Adicionar Produto ao Carrinho.  |
|                | 4. O sistema solicita o ID do produto.                         |
|                | 5. O usuário digita o produto escolhido.                       |
|                | 6. O sistema solicita a quantidade do produto escolhido.       |
|                | 7. O usuário digita a quantidade desejada.                     |
|                | 8. O sistema adiciona o produto ao carrinho.                   |
| **Fluxo Secundário** | 5.1 O usuário digita um produto que não existe.            |
|                | 5.2 O sistema retorna que o produto não existe.                |
|                | 5.3 O sistema solicita outro identificador de produto para ser digitado. |
|                | 5.4 Retorna para o passo 5 do fluxo principal.                                    |
|                | 6.1 O usuário digita uma quantidade maior que a disponível no estoque do produto escolhido. |
|                | 6.2 O sistema retorna mensagem de erro informando que a quantidade não está disponível |
|                | 6.3 Retorna para o passo 2 do fluxo principal.                                    |


## UC_03 | Visualizar Carrinho
| Campo             | Descrição                                                      |
|-------------------|----------------------------------------------------------------|
| **UC - 03**       | **Visualizar Carrinho**                                        |
| **Ator Principal**| Usuário                                                        |
| **Pré-condições** | Usuário precisa estar online no sistema com um identificador único. |
| **Pós-condições** | Sistema exibe os produtos que foram adicionados.    |
| **Fluxo Principal**| 1. O Usuário entra no sistema com um identificador único.      |
|                   | 2. O sistema exibe as ações que o usuário pode realizar.       |
|                   | 3. O usuário seleciona a opção Visualizar Carrinho.            |
|                   | 4. O sistema exibe os produtos que o usuário adicionou ao carrinho. |
| **Fluxo Secundário**| 4.1 Se o usuário não tiver adicionado nada ao carrinho, o sistema informará que não existem produtos no carrinho. |
|                   | 4.2 Retorna ao passo 2 do fluxo principal.                                        |
                                     


## UC_04 | Visualizar Extrato
| Item             | Descrição                                                              |
|-------------------|------------------------------------------------------------------------|
| **UC - 04**       | **Visualizar Extrato**                                                 |
| **Ator Principal**| Usuário                                                                |
| **Pré-condições** | Usuário precisa estar online no sistema com um identificador único.    |
| **Pós-condições** | Sistema exibe extratos.|
| **Fluxo Principal**| 1. O Usuário entra no sistema com um identificador único.              |
|                   | 2. O sistema exibe as ações que o usuário pode realizar.               |
|                   | 3. O usuário seleciona a opção admin.                                  |
|                   | 4. O sistema exibe as ações de administração.                          |
|                   | 5. O usuário seleciona a opção Visualizar Extrato.                     |
|                   | 6. O sistema exibe o Extrato das compras históricas do software.       |
| **Fluxo Secundário**| 5.1 Se nenhum usuário tiver efetuado alguma compra, o sistema então informará que o extrato está vazio. |
|                   | 5.2 Retorna ao passo 2 do fluxo principal.                                               |


## UC_05 | Finalizar Compra
| Campo             | Descrição                                                                                   |
|-------------------|---------------------------------------------------------------------------------------------|
| **UC - 05**       | **Finalizar Compra**                                                                        |
| **Ator Principal**| Usuário                                                                                     |
| **Pré-condições** | Usuário precisa adicionar um produto, que tenha estoque disponível na quantidade desejada, ao carrinho. |
| **Pós-condições** | Sistema exibe mensagem "Compra Finalizada!" e a quantidade do produto escolhido é atualizada no estoque. |
| **Fluxo Principal**| 1. O Usuário, já com produtos no carrinho, seleciona a opção de finalizar a compra.         |
|                   | 2. O sistema exibe mensagem de confirmação da compra. |
|                   | 3. O sistema atualiza a base de dados do estoque subtraindo a quantidade que foi comprada                                   |
|                   | 4. O sistema zera o carrinho de compras e retorna para a escolha de opções.