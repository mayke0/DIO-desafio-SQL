use ecommerce;

-- =========================
-- CLIENTES (PF e PJ)
-- =========================
insert into clients (Fname, Minit, Lname, CPF, CNPJ, Address) values
('Maria', 'A', 'Silva', '12345678901', null, 'Rua das Flores, 100 - RJ'),
('João', 'B', 'Souza', '98765432100', null, 'Av. Brasil, 200 - SP'),
('EmpresaX', null, null, null, '12345678000199', 'Rua Comercial, 500 - SP');

-- =========================
-- PRODUTOS
-- =========================
insert into product (Pname, classification_kids, category, avaliacao, size) values
('Notebook Dell', false, 'Eletrônico', 4.5, '15 polegadas'),
('Camiseta Polo', false, 'Vestimenta', 4.0, 'M'),
('Boneca Barbie', true, 'Brinquedos', 5.0, null),
('Arroz 5kg', false, 'Alimentos', 3.5, '5kg'),
('Sofá Retrátil', false, 'Móveis', 4.2, '2x1,5m');

-- =========================
-- PAGAMENTOS
-- =========================
insert into payments (idClient, typePayment, limitAvailable) values
(1, 'Cartão', 2000),
(1, 'Boleto', 0),
(2, 'Cartão', 1500),
(3, 'Dois Cartoes', 5000);

-- =========================
-- PEDIDOS
-- =========================
insert into orders (idOrdersClient, ordersStatus, ordersDescription, sendValue, paymentCash) values
(1, 'Confirmado', 'Compra via App', 20, false),
(2, 'Em processamento', 'Compra via Site', 15, true),
(3, 'Confirmado', 'Compra via App', 30, false);

-- =========================
-- ENTREGA
-- =========================
insert into delivery (idOrder, trackingCode, deliveryStatus) values
(1, 'BR123456789', 'Em trânsito'),
(2, 'BR987654321', 'Postado'),
(3, 'BR555555555', 'Entregue');

-- =========================
-- ESTOQUE
-- =========================
insert into productStorage (storageLocation, quantity) values
('Rio de Janeiro', 100),
('São Paulo', 200),
('Minas Gerais', 50);

-- =========================
-- FORNECEDORES
-- =========================
insert into supplier (SocialName, CNPJ, contact) values
('Fornecedor A', '11111111000111', '21999999999'),
('Fornecedor B', '22222222000122', '11988888888');

-- =========================
-- VENDEDORES
-- =========================
insert into seller (SocialName, AbstName, CNPJ, CPF, location, contact) values
('Loja Tech', 'Tech', '33333333000133', null, 'Rio de Janeiro', '21977777777'),
('Moda SP', 'Moda', null, '12312312311', 'São Paulo', '11966666666');

-- =========================
-- RELACIONAMENTOS
-- =========================
insert into productSeller (idPseller, idPproduct, prodQuantity) values
(1, 1, 10),
(1, 2, 20),
(2, 3, 15);

insert into productOrder (idPOproduct, idPOorder, poQuantity, poStatus) values
(1, 1, 1, 'Disponível'),
(2, 1, 2, 'Disponível'),
(3, 2, 1, 'Disponível');

insert into storageLocation (idLproduct, idLstorage, location) values
(1, 1, 'RJ'),
(2, 2, 'SP'),
(3, 3, 'MG');

insert into productSupplier (idPsSupplier, idPsProduct, quantity) values
(1, 1, 50),
(1, 2, 100),
(2, 3, 200),
(2, 4, 300);

select Fname, Lname, Address from clients;

select * from product
where category = 'Eletrônico' and avaliacao >= 4;

select o.idOrders, sum(po.poQuantity * 50) as valor_estimado
from orders o
join productOrder po on o.idOrders = po.idPOorder
group by o.idOrders;

select Pname, avaliacao
from product
order by avaliacao desc;

select c.Fname, c.Lname, count(o.idOrders) as total_pedidos
from clients c
join orders o on c.idClient = o.idOrdersClient
group by c.idClient
having count(o.idOrders) > 1;

select s.SocialName as Fornecedor, p.Pname as Produto, ps.quantity as Quantidade
from supplier s
join productSupplier ps on s.idSupplier = ps.idPsSupplier
join product p on ps.idPsProduct = p.idProduct;

select se.SocialName as Vendedor, su.SocialName as Fornecedor
from seller se
join supplier su on se.CNPJ = su.CNPJ;

select p.Pname, st.storageLocation, st.quantity
from product p
join storageLocation sl on p.idProduct = sl.idLproduct
join productStorage st on sl.idLstorage = st.idProdStorage;

select o.idOrders, d.trackingCode, d.deliveryStatus
from orders o
join delivery d on o.idOrders = d.idOrder;