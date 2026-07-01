2025-01-28 18:06

Status: #concluido 

Tags: [[Sistemas-Operacionais]] | [[Linux]] 

---- 
# 1-1 Grep

**Global Regular Expression Print** esse comando nois permite buscar textos de arquivos ou siada de comandos Ele permite filtrar informações de forma rápida e eficiente.

#### sintaxe 

````
$grep atributo "busca" arquivo 
````

#### Atributos  Comum 

| Atributos | Descrição                                                            |
| --------- | -------------------------------------------------------------------- |
| -i        | **Ignora maiúsculas/minúsculas** na busca.                           |
| -n        | **Exibe o número da linha** onde o padrão foi encontrado.            |
| -r        | **Busca recursivamente** dentro de diretórios.                       |
| -l        | **Exibe apenas os nomes dos arquivos** que contêm o padrão.          |
| -v        | **Mostra as linhas que NÃO contêm o padrão** (inverso).              |
| -c        | **Conta o número de ocorrências** encontradas.                       |
| -e        | Habilita **expressões regulares avançadas** (equivalente a `egrep`). |


# 1-2 Less

less is more esse comando permite fazer a paginação de um arquivo extenso  ou saída de comando 
#### sintaxe 

````
$less arquivo
````

# 1-3 Pwd

print working directory exibe o diretório atual em que vc estar no terminal 
#### sintaxe 

````
$pwd atributos 
````

#### Atributos  Comum 

| Atributos | Descrição                                                        |
| --------- | ---------------------------------------------------------------- |
| -L        | **(Padrão)** Mostra o caminho lógico, seguindo links simbólicos. |
| -p        | Mostra o caminho **real**, sem seguir links simbólicos.          |

# 1-4 Diff

difference ele **comparar arquivos linha por linha** e mostrar as diferenças entre eles
#### sintaxe 

````
$diff atributo arquivo1 arquivo2 
````

#### Atributos  Comum 

| Atributo                   | Descrição                                          |
| -------------------------- | -------------------------------------------------- |
| -y                         | **Exibe lado a lado** para facilitar a comparação. |
| -y --suppress-common-lines | mostra apenas as diferenças.                       |
| -c                         | Mostra **mais contexto** nas diferenças            |
| -u                         | Exibe as diferenças no formato **unificado**       |
| -r                         | Compara **recursivamente** diretórios inteiros.    |

# 1-5 File

esse comado mostra o tipo do arquivo 
#### sintaxe 

````
$file atributo arquivo 
````

#### Atributos  Comum 


| Atributos | Descrição                          |
| --------- | ---------------------------------- |
| -b        | Oculta o nome do arquivo na saída. |
| -i        | Exibe o **MIME type** do arquivo.  |
| -L        | Segue links simbólicos.            |
| -z        | Analisa arquivos compactados.      |

# 1-6 Find 

é usado para **buscar arquivos e diretórios** com base em nome, tamanho, data de modificação, permissões

#### sintaxe 

````
$find CAMINHO Atributo AÇÃO
````
- **CAMINHO** → Onde procurar (ex: `/home`, `.` para diretório atual).
- **AÇÃO** → O que fazer com os arquivos encontrados (ex: excluir, mover, executar um comando).

#### Atributos  Comum 

- FILTROS DE BUSCA

| **Atributos** | Descrição                                              |
| ------------- | ------------------------------------------------------ |
| -name "NOME"  | Busca por nome (sensível a maiúsculas/minúsculas).     |
| -iname "NOME" | Busca por nome (ignora maiúsculas/minúsculas).         |
| -type f       | Procura **apenas arquivos**.                           |
| -type d       | Procura **apenas diretórios**.                         |
| -size +100M   | Arquivos **maiores que 100MB** (`-100M` para menores). |
| -empty        | Encontra arquivos **ou diretórios vazios**.            |
| -user usuario | Arquivos pertencentes a um usuário específico.         |
| -group grupo  | Arquivos pertencentes a um grupo específico.           |
| -perm 644     | Arquivos com permissão **exata** 644.                  |
| -perm -u+x    | Arquivos onde o usuário **tem permissão de execução**. |

# 1-7 Head 

Head **exibir as primeiras linhas** de um arquivo
#### sintaxe 

````
$head atributos arquivo
````

#### Atributos  Comum 


| Atributos  | Descrição                                         |
| ---------- | ------------------------------------------------- |
| -n Numero  | Exibe as **N primeiras linhas** do arquivo.       |
| -c Numero  | Exibe os **N primeiros bytes** do arquivo.        |
| -q         | Oculta cabeçalhos ao usar múltiplos arquivos.     |
| -v         | Sempre exibe o nome do arquivo antes do conteúdo. |

# 1-8 tail

**exibir as últimas linhas** de um arquivo
#### sintaxe 

````
$tail  atributos arquivo
````

#### Atributos  Comum 

| Atributos | Descrição                                                        |
| --------- | ---------------------------------------------------------------- |
| -n Numero | Exibe as **N últimas linhas** do arquivo.                        |
| -c Numero | Exibe os **N últimos bytes** do arquivo.                         |
| -f        | **Monitorar o arquivo em tempo real** (útil para logs).          |
| -s Numero | Define um **intervalo de atualização** em segundos ao usar `-f`. |

# 1-9 Sort

**ordenar linhas de um arquivo de texto**
#### sintaxe 

````
$sort  atributos arquivo
````

#### Atributos  Comum 


| Atributos | Descrição                                         |
| --------- | ------------------------------------------------- |
| -n        | Ordenação numérica (1, 2, 10, 20, …).             |
| -r        | Ordem reversa (Z → A ou maior → menor).           |
| -u        | Remove duplicatas.                                |
| -k Numero | Ordena a partir da coluna `N`.                    |
| -h        | Ordena tamanhos de arquivos (`1K`, `2M`, `3G` …). |

----- 
# Referencias 

- [Livro Como o Linux funciona: O que todo superusuário deveria saber](https://www.kufunda.net/publicdocs/Como%20o%20Linux%20Funciona%20O%20que%20todo%20superusu%C3%A1rio%20deveria%20saber%20(Brian%20Ward).pdf)

