Este projeto foi desenvolvido atualizando o padrão Arquitetural MVC, como apresentado abaixo:
<br>📦Projeto
<br>┣ 📂Controller
<br>┃ ┣ 📜ControlaCompra.php
<br>┃ ┣ 📜ControlaProduto.php
<br>┃ ┗ 📜ControlaVenda.php
<br>┣ 📂Model
<br>┃ ┣ 📜Compra.php
<br>┃ ┣ 📜ConectaBanco.php
<br>┃ ┣ 📜Produto.php
<br>┃ ┣ 📜ProdutoCompra.php
<br>┃ ┣ 📜ProdutoVenda.php
<br> ┃ ┗ 📜Venda.php
<br> ┗ 📂View
<br> ┃ ┣ 📂Auxiliares
<br> ┃ ┃ ┗ 📜Cabecalho.php
<br> ┃ ┗ 📜Index.php

***
Abaixo (figura 1) é apresentado o diagrama de componentes.
![Diagrama_Componentes_PNG](https://user-images.githubusercontent.com/53890167/160027205-db35c138-13e9-4886-a3cc-753609a6d20d.png)
<br>_figura 1: Diagrama de Componentes_

***

Ao executar a ferramenta [PHPloc](https://github.com/sebastianbergmann/phploc) foi possível obter várias métricas do código-fonte disponíveis abaixo (figura 2). Dentre elas, é possível destacar o número de Linhas de Código (LOC): 325, sendo que 12 são de comentários, 83 de Linhas Lógicas de Código (LLOC) e as restantes são Linhas de Código Não Comentadas (NCLOC). É possível observar também a Complexidade Ciclomática (por linhas lógicas) em 0,14.
![Analise_PNG](https://user-images.githubusercontent.com/53890167/160055913-789ac522-3261-4b8d-9fd3-d70ef2c31963.png)
<br>_figura 2: análise de código-fonte_

***
Durante o desenvolvimento do _software_ houve um certo cuidado com alguma propriedade, sendo ela: Integridade Conceitual, cuidando para que haja um padrão de nome de variáveis, métodos e arquivos; Ocultamento de Informação, separando as responsabilidades das classes e com isso ganhando pontos em coesão; Houve também a busca pelos Princípios SOLID com auxílio da Arquitetura MVC utilizada. O recorte abaixo (figura 3) é um exemplo de código com alta coesão empregado no arquivo "produto.php", responsável apenas pelas consultas SQL referentes à ele.
![Recorte_Codigo_PNG](https://user-images.githubusercontent.com/53890167/160057943-769c2cf3-6b43-4bc3-8c93-d435d9d414dc.png)
<br>_figura 3: Recorte de código_
