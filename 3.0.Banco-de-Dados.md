# Tabelas
![{Tabela}](https://github.com/user-attachments/assets/7c3171be-8470-48f9-b5fb-93e37ddcc4b4)
* [Tabelas.pdf](https://github.com/user-attachments/files/17935321/Tabelas.pdf)

# Modelo Logico
![{Modelo}](https://github.com/user-attachments/assets/ebd7c0bf-ff9f-40a5-ab8f-f83c715f43fd)
* [Modelo Logico.pdf](https://github.com/user-attachments/files/17935331/Modelo.Logico.pdf)

# Script
```bash
CREATE TABLE Produto 
( 
 idProduto INT PRIMARY KEY AUTO_INCREMENT,  
 prod_nome VARCHAR(n) NOT NULL,  
); 

CREATE TABLE Cliente 
( 
 idCliente INT PRIMARY KEY AUTO_INCREMENT,  
 cli_cnpj INT NOT NULL,  
 cli_nome VARCHAR(n) NOT NULL,  
 cli_empresa VARCHAR(n),  
 cli_telefone INT NOT NULL,  
 cli_rua VARCHAR(n) NOT NULL,  
 cli_numero INT NOT NULL,  
 cli_cidade VARCHAR(n) NOT NULL,  
 cli_estado VARCHAR(n) NOT NULL,  
 UNIQUE (cli_cnpj)
); 

CREATE TABLE Status 
( 
 idStatus INT PRIMARY KEY AUTO_INCREMENT,  
 st_nome VARCHAR(n) NOT NULL,  
); 

CREATE TABLE Lucro 
( 
 idLucro INT PRIMARY KEY AUTO_INCREMENT,  
 luc_mes DATE NOT NULL,  
 luc_qtd FLOAT NOT NULL,  
 idPedido INT,  
 idPedido INT,  
); 

CREATE TABLE Custo 
( 
 idCusto INT PRIMARY KEY AUTO_INCREMENT,  
 cus_mes DATE NOT NULL,  
 cus_qtd FLOAT NOT NULL,  
 idPedido INT,  
 idPedido INT,  
); 

CREATE TABLE Grafica 
( 
 idGrafica INT PRIMARY KEY AUTO_INCREMENT,  
 idPedido INT NOT NULL,  
 graf_id INT NOT NULL,  
 graf_Dtentrada DATE,  
 graf_DtPrevisao DATE,  
 UNIQUE (graf_id)
); 

CREATE TABLE Pedido 
( 
 idPedido INT PRIMARY KEY AUTO_INCREMENT,  
 idCliente INT,  
 idProduto INT NOT NULL,  
 idStatus INT NOT NULL,  
 ped_quantidade INT NOT NULL,  
 ped_preco FLOAT NOT NULL,  
 ped_custo FLOAT NOT NULL,  
 ped_frete FLOAT NOT NULL,  
 idCusto INT,  
 idLucro INT,  
); 

ALTER TABLE Lucro ADD FOREIGN KEY(idPedido) REFERENCES Pedido (idPedido)
ALTER TABLE Lucro ADD FOREIGN KEY(idPedido) REFERENCES Pedido (idPedido)
ALTER TABLE Custo ADD FOREIGN KEY(idPedido) REFERENCES Pedido (idPedido)
ALTER TABLE Custo ADD FOREIGN KEY(idPedido) REFERENCES Pedido (idPedido)
ALTER TABLE Grafica ADD FOREIGN KEY(idPedido) REFERENCES Produto (idPedido)
ALTER TABLE Pedido ADD FOREIGN KEY(idCliente) REFERENCES Produto (idCliente)
ALTER TABLE Pedido ADD FOREIGN KEY(idProduto) REFERENCES Produto (idProduto)
ALTER TABLE Pedido ADD FOREIGN KEY(idStatus) REFERENCES Status (idStatus)
ALTER TABLE Pedido ADD FOREIGN KEY(idCusto) REFERENCES Custo (idCusto)
ALTER TABLE Pedido ADD FOREIGN KEY(idLucro) REFERENCES Lucro (idLucro)
```