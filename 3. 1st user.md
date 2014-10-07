Irão reparar que assim que criem a base de dados e adicionarem a estrutura e os dados base, não conseguirão fazer login no sistema, isso porque não existe qualquer utilizador na base de dados.

Vamos considerar que querem criar um utilizador com os seguintes dados:


* username = antonio
* password = Be3ewreB
* email = antonio@laemcasa.pt

Sendo assim deverão na base de dados que criaram, executar o seguinte comando SQL:

`INSERT INTO prefix_users (name, password, rank, email) VALUES ('antonio', sha1(md5(sha1(md5('Be3ewreB')))), 'owner', 'antonio@laemcasa.pt
')`

E está feito! ;)