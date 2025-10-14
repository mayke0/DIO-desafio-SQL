🛒 E-commerce Database
Este projeto implementa a modelagem de um banco de dados relacional para um sistema de E-commerce, contemplando clientes (PF e PJ), produtos, fornecedores, vendedores, pedidos, pagamentos, entregas e estoques.
O objetivo é fornecer uma base sólida para estudos de modelagem conceitual, lógica e física, além de consultas SQL mais avançadas.

📌 Funcionalidades do Banco de Dados
- Cadastro de clientes (Pessoa Física ou Jurídica, com restrição para não ter ambos os dados).
- Cadastro de produtos com categorias, avaliações e dimensões.
- Controle de fornecedores e vendedores.
- Registro de pedidos com múltiplas formas de pagamento.
- Controle de estoque e localização de produtos.
- Registro de entregas com código de rastreio e status.
- Relacionamentos entre entidades (EER refinado).

🗂 Estrutura do Projeto
- Criação do Banco de Dados
Arquivo SQL com CREATE DATABASE, tabelas, chaves primárias, estrangeiras e constraints.
- Inserção de Dados
Script com INSERT INTO para popular as tabelas com dados de teste.
- Consultas SQL
Exemplos de queries simples e avançadas, incluindo:
- SELECT com filtros (WHERE)
- Atributos derivados (SUM, COUNT)
- Ordenação (ORDER BY)
- Agrupamento com condições (GROUP BY + HAVING)
- Junções (JOIN) entre múltiplas tabelas
