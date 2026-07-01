2025-02-08 22:59

Status: #Em-desenvolvimento 

Tags: [[Sistemas-Operacionais]] | [[Linux]] 

---- 
# 1-1 Hierarquia De Diretórios
#
# 1-2 CD
 change directoy e um comando utilizado para mudar de diretorio no terminal ele faz a alteraçao trabalho corrente do shell
 
#### sintaxe 
 
 ````
 $cd diretorio
````

se não for referenciado nenhum diretório  o shell retornará para o seu diretório home, 

# 1-3 MKDIR 
make directory é um comando utilizado para a criação de diretórios


#### sintaxe 
 
````
$mkdir atributo diretorio
````

#### atributos  Comum 


| Atributo | Descrição                                                           |
| -------- | ------------------------------------------------------------------- |
| -p       | **Cria diretórios pai automaticamente** (sem erro se já existirem). |
| -v       | **Mostra mensagens** indicando quais diretórios foram criados.      |
| -m       | Define permissões para o novo diretório.                            |

# 1-4 RMDIR

remover directory é utilizado para remover diretórios vazios 

#### sintaxe 

````
$rmdir atributos diretorio 
````

#### atributos  Comum 

| Atributos | Descrição                                                                                  |
| --------- | ------------------------------------------------------------------------------------------ |
| -p        | **Remove diretórios aninhados** se estiverem vazios.                                       |
| -v        | **Exibe mensagens** informando a remoção dos diretórios.                                   |
| -r        | especifica uma remoção recursiva para apagar repetidamente tudo o que estiver em diretório |
| -f        | força a operação de remoção                                                                |
| -rf       | poderá ser usado para apagar um diretório e o seu conteúdo, mas tome cuidado               |

----- 
# Referencias 
- [Livro Como o Linux funciona: O que todo superusuário deveria saber](https://www.kufunda.net/publicdocs/Como%20o%20Linux%20Funciona%20O%20que%20todo%20superusu%C3%A1rio%20deveria%20saber%20(Brian%20Ward).pdf)