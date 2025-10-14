-- Criar banco
create database ecommerce;
use ecommerce;

-- =========================
-- CLIENTES (PF e PJ)
-- =========================
create table clients(
    idClient int auto_increment primary key,
    Fname varchar(30),
    Minit char(3),
    Lname varchar(30),
    CPF char(11) unique,
    CNPJ char(14) unique,
    Address varchar(100),
    constraint chk_tipo_cliente check (
        (CPF is not null and CNPJ is null) or
        (CNPJ is not null and CPF is null)
    )
);

-- =========================
-- PRODUTOS
-- =========================
create table product(
    idProduct int auto_increment primary key,
    Pname varchar(50) not null,
    classification_kids bool,
    category enum('Eletrônico','Vestimenta','Brinquedos','Alimentos','Móveis') not null,
    avaliacao float default 0,
    size varchar(20)
);

-- =========================
-- PAGAMENTOS (1 cliente pode ter várias formas)
-- =========================
create table payments(
    idPayment int auto_increment primary key,
    idClient int,
    typePayment enum('Boleto','Cartão','Dois Cartoes'),
    limitAvailable float,
    constraint fk_payment_client foreign key (idClient) references clients(idClient)
);

-- =========================
-- PEDIDOS
-- =========================
create table orders(
    idOrders int auto_increment primary key,
    idOrdersClient int,
    ordersStatus enum('Cancelado','Confirmado','Em processamento','Compra via App','Compra via Site') default 'Em processamento',
    ordersDescription varchar(255),
    sendValue float default 10,
    paymentCash bool default false,
    constraint fk_orders_client foreign key (idOrdersClient) references clients(idClient)
);

-- =========================
-- ENTREGA (com rastreio)
-- =========================
create table delivery(
    idDelivery int auto_increment primary key,
    idOrder int,
    trackingCode varchar(50) not null,
    deliveryStatus enum('Postado','Em trânsito','Entregue','Devolvido') default 'Postado',
    constraint fk_delivery_order foreign key (idOrder) references orders(idOrders)
);

-- =========================
-- ESTOQUE
-- =========================
create table productStorage(
    idProdStorage int auto_increment primary key,
    storageLocation varchar(255),
    quantity int default 0
);

-- =========================
-- FORNECEDORES
-- =========================
create table supplier(
    idSupplier int auto_increment primary key,
    SocialName varchar(255) not null,
    CNPJ char(14) not null unique,
    contact char(11) not null
);

-- =========================
-- VENDEDORES
-- =========================
create table seller(
    idSeller int auto_increment primary key,
    SocialName varchar(255) not null,
    AbstName varchar(255),
    CNPJ char(14) unique,
    CPF char(11) unique,
    location varchar(255),
    contact char(11) not null
);

-- =========================
-- RELACIONAMENTOS
-- =========================
create table productSeller(
    idPseller int,
    idPproduct int,
    prodQuantity int default 1,
    primary key (idPseller, idPproduct),
    foreign key (idPseller) references seller(idSeller),
    foreign key (idPproduct) references product(idProduct)
);

create table productOrder(
    idPOproduct int,
    idPOorder int,
    poQuantity int default 1,
    poStatus enum('Disponível','Sem estoque') default 'Disponível',
    primary key (idPOproduct, idPOorder),
    foreign key (idPOproduct) references product(idProduct),
    foreign key (idPOorder) references orders(idOrders)
);

create table storageLocation(
    idLproduct int,
    idLstorage int,
    location varchar(255) not null,
    primary key (idLproduct, idLstorage),
    foreign key (idLproduct) references product(idProduct),
    foreign key (idLstorage) references productStorage(idProdStorage)
);

create table productSupplier(
    idPsSupplier int,
    idPsProduct int,
    quantity int not null,
    primary key (idPsSupplier, idPsProduct),
    foreign key (idPsSupplier) references supplier(idSupplier),
    foreign key (idPsProduct) references product(idProduct)
);