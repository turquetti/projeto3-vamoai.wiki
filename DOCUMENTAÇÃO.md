<h1 align="center"> DOCUMENTAÇÃO </h1> 

Esse projeto fez uso de diversos bancos de dados do **Game of Thrones**, a fim de retirar informações interessante da série. 


### Acesso ao banco 
Siga os passos a seguir para acessar o nosso banco localmente:

1. Baixe os arquivos .csv disponíveis no nosso repositório: https://github.com/turquetti/projeto3-vamoai/tree/main/database;
2. Utilizando um _software_ de gerenciamento de banco de dados, rode as _schemas_ criadas, disponíveis no repositório: https://github.com/turquetti/projeto3-vamoai/blob/main/queries/schemas.sql;
3. Realize a carga de dados, via copy, com o comando:
`COPY <NOME_TABELA>
FROM 'path/do/arquivo.csv'
DELIMITER ','
CSV header`
4. E pronto! Dados importados! Agora é só explorar o banco :-)




