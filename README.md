
# Projeto de E-Commerce Console

Este é um projeto de um sistema de E-commerce simples, desenvolvido em Java e operado via linha de comando. O sistema simula as operações básicas de uma loja virtual, incluindo gestão de clientes, produtos e um ciclo de vida completo de pedidos, com funcionalidades avançadas como cupons de desconto flexíveis.

## Funcionalidades

- **Gestão de Clientes**: Cadastrar, listar e atualizar clientes. A exclusão não é permitida para manter o histórico.
- **Gestão de Produtos**: Cadastrar, listar, atualizar e agrupar produtos por departamento.
- **Ciclo de Pedidos Completo**: Criar pedidos, adicionar, remover e modificar itens.
- **Sistema de Descontos Flexível**: Suporte para cupons de desconto com data de validade, utilizando o padrão de projeto **Strategy** para regras de desconto (valor fixo, porcentagem e regras compostas).
- **Fluxo de Pagamento Automatizado**: O pedido passa pelos status `ABERTO` -> `AGUARDANDO_PAGAMENTO` -> `PAGO` -> `FINALIZADO`. A entrega é acionada automaticamente após a confirmação do pagamento.
- **Menu Interativo**: Uma interface de console amigável para facilitar a interação do usuário com todas as funcionalidades do sistema.
- **Persistência em Memória**: Os dados são armazenados em repositórios genéricos que operam em memória durante a execução do programa.

## Tecnologias Utilizadas

- **Java 17**

## Como Executar

1. **Pré-requisitos**:
   - Ter o JDK 17 (ou superior) instalado e configurado no PATH do sistema.

2. **Compilação**:
   - Abra um terminal na raiz do projeto.
   - Crie um diretório para os arquivos compilados (ex: `out`):
     ```sh
     mkdir out
     ```
   - Compile todos os arquivos `.java` para o diretório de saída:
     ```sh
     javac -d out src/**/*.java
     ```

3. **Execução**:
   - Execute a classe principal a partir do diretório `out`:
     ```sh
     java -cp out Main
     ```
   - O menu interativo será exibido no console.

## Estrutura do Projeto

O projeto segue uma arquitetura em camadas para separar as responsabilidades:

- `src/model`: Contém as classes de domínio (`Client`, `Product`, `Order`), enums (`OrderStatus`) e as interfaces e implementações do padrão Strategy para descontos (`DiscountStrategy`, `FixedValueDiscount`, etc.).
- `src/repository`: Simula a camada de persistência de dados. Utiliza um `GenericRepository` para operações CRUD em memória.
- `src/service`: Contém a lógica de negócio da aplicação (ex: `OrderService` orquestra as regras de validação de pedidos).
- `src/controller`: Faz a ponte entre a interface do usuário (`Main`) e os serviços, desacoplando a lógica de negócio da UI.
- `src/Main.java`: Ponto de entrada da aplicação. É responsável por renderizar o menu interativo e capturar a entrada do usuário.

## Regras de Negócio Implementadas

- **Clientes e Produtos**: Não podem ser excluídos para manter a integridade do histórico de pedidos.
- **Pedidos**:
  - Um pedido é sempre iniciado com o status `ABERTO`.
  - Itens e cupons só podem ser manipulados em pedidos com status `ABERTO`.
  - Para finalizar um pedido, ele deve conter ao menos um item e o valor total (com desconto) deve ser maior que zero.
  - Ao finalizar, o status do pedido muda para `AGUARDANDO_PAGAMENTO` e o cupom (se houver) é marcado como utilizado.
  - O pagamento só pode ser efetuado em pedidos com status `AGUARDANDO_PAGAMENTO`.
  - Após o pagamento, o pedido é automaticamente marcado como `PAGO` e, em seguida, `FINALIZADO` (simulando a entrega).
- **Cupons de Desconto**:
  - São validados por código e data de validade antes de serem aplicados.
  - Um cupom já utilizado ou expirado não pode ser aplicado.
