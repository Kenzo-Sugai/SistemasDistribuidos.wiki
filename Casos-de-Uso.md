
![image](https://github.com/Kenzo-Sugai/SistemasDistribuidos/assets/79611160/584bfac0-bb27-4c12-b170-5db7ceadae27)

UC - 01 | Visualizar Produtos
Ator Principal: Usuário

Pré-condições: Usuário precisa estar online no sistema com um identificador único.

Pós-condições: Não possui.

Fluxo Principal:

1. O Usuário entra no sistema com um identificador único.
2. O sistema exibe as ações que o usuário pode realizar.
3. O usuário seleciona a opção Visualizar Produtos.
4. O sistema exibe os produtos esgotados e disponíveis da loja.
5. O sistema verifica as credenciais do usuário.

UC - 02 | Adicionar Produto ao Carrinho
Ator Principal: Usuário

Pré-Condições:
O produto precisa estar com estoque maior que zero.
A quantidade de produtos escolhida pelo usuário precisa ser menor ou igual do que a quantidade disponível.

Fluxo Principal:

1. O usuário entra no sistema com um identificador único.
2. O sistema exibe as ações que o usuário pode realizar.
3. O usuário seleciona a opção Adicionar Produto ao Carrinho.
4. O sistema solicita o ID do produto.
5. O usuário digita o produto escolhido.
6. O sistema solicita a quantidade do produto escolhido.
7. O usuário digita a quantidade desejada.
8. O sistema adiciona o produto ao carrinho.

Fluxo Secundário:
5.1 O usuário digita um produto que não existe.
5.2 O sistema retorna que o produto não existe.
5.3 O sistema solicita outro identificador de produto para ser digitado.
5.4 Retorna para o passo 5.

6.1 O usuário digita uma quantidade maior que a disponível no estoque do produto escolhido.
6.2 O sistema retorna mensagem de erro informando que a quantidade não está disponível
6.3 Retorna para o passo 2.
