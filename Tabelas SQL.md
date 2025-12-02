# Tabelas SQL



CREATE DATABASE farmacia;



USE farmacia;



CREATE TABLE Cliente (

    id\_cliente INT AUTO\_INCREMENT PRIMARY KEY,

    nome VARCHAR(100) NOT NULL,

    telefone VARCHAR(20),

    email VARCHAR(100)

);



CREATE TABLE Medicamento (

    id\_medicamento INT AUTO\_INCREMENT PRIMARY KEY,

    nome VARCHAR(100) NOT NULL,

    fabricante VARCHAR(100),

    preco DECIMAL(10,2) NOT NULL

);



CREATE TABLE Venda (

    id\_venda INT AUTO\_INCREMENT PRIMARY KEY,

    id\_cliente INT NOT NULL,

    data\_venda DATE NOT NULL,

    valor\_total DECIMAL(10,2),

    FOREIGN KEY (id\_cliente) REFERENCES Cliente(id\_cliente)

);



CREATE TABLE Item\_Venda (

    id\_item INT AUTO\_INCREMENT PRIMARY KEY,

    id\_venda INT NOT NULL,

    id\_medicamento INT NOT NULL,

    quantidade INT NOT NULL,

    preco\_unitario DECIMAL(10,2) NOT NULL,

    FOREIGN KEY (id\_venda) REFERENCES Venda(id\_venda),

    FOREIGN KEY (id\_medicamento) REFERENCES Medicamento(id\_medicamento)

);





##### --Cadastros--



\-**CLIENTES**



INSERT INTO `cliente`(`id\\\_cliente`, `nome`, `telefone`, `email`) VALUES ('001','Isabela Nascimento','1999253664','belabiansc@gmail.com')



INSERT INTO `cliente`(`id\\\_cliente`, `nome`, `telefone`, `email`) VALUES ('002','Ana Livia Prado','1999264852','anaaprado@gmail.com')



**-MEDICAMENTOS**



INSERT INTO `medicamento`(`id\\\_medicamento`, `nome`, `fabricante`, `preco`) VALUES ('1','Dipirona','EMS','5,50')



INSERT INTO `medicamento`(`id\\\_medicamento`, `nome`, `fabricante`, `preco`) VALUES ('2','Buscofem','Boehringer Ingelheim', '40.00')



**-VENDAS**



INSERT INTO `venda`(`id\\\_venda`, `id\\\_cliente`, `data\\\_venda`, `valor\\\_total`) VALUES ('2','1','2025-11-10','40.00')



INSERT INTO `venda`(`id\\\_venda`, `id\\\_cliente`, `data\\\_venda`, `valor\\\_total`) VALUES ('1','2','2025-11-11','45.00')

