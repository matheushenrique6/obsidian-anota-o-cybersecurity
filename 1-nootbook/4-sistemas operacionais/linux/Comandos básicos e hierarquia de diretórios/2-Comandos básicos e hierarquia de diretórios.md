2025-01-27 15:45

Status: #concluido  

Tags: [[Sistemas-Operacionais]] | [[Linux]] 

---- 
# 1-1Bourne shell

o shell e um interpretador de comandos uma linguagem script com python entre outras ele processa comandos digitados pelo usuário ou extraídos de script Foi um dos primeiros shells criados e serviu de base para shells modernos como **Bash** que utilizado no [[1-Linux|1-Linux]] 

## 1-2 Cat. 

 e um comando Linux que nos permite visualizar o  conteúdo de um ou mais arquivo

 #### sintaxe 
 ````
 $ cat aquivo1 aquivo2 ...
````

![[Captura de tela 2025-02-05 213234 1.png]]
/etc/passwd, que contém informações do sistema  

## 1.3 Entrada e Saída  Padrão 

 o Linux utiliza o stream  de 1/0  para ler e escrever dados Os processos leem dados dos streams de entrada e escrevem dados nos streams de saída. A fonte de um stream de entrada pode ser um arquivo, um dispositivo, um terminal ou até mesmo o stream de saída de outro processo
um exemplo pratico disso e [[#1.2 Cat.|Cat]]  se digitamos no termina sem um  exemplificar um arquivo teremos um  stream de entrada o terminal vai repetir tudo o que for digitado  isso aconte pelo fato do  [[#1.2 Cat.|Cat]] leu do stream da entrada-padrão (standard input) disponibilizado pelo kernel do Linux
 ![[Gravação de Tela 2025-02-07 151355.mp4]]
# 1-4 LS
 Ls é a abreviação de  listing  basicamente esse comando faz a listagem dos conteúdos de um diretório   
#### sintaxe

````
$ls atributo 
````
pode ser utilizado algum dois atributos a baixo  

#### atributos  Comum 

| atributo     | Descrição                                                            |
| ------------ | -------------------------------------------------------------------- |
| -a           | Mostra **todos** os arquivos, incluindo os ocultos (                 |
| -L           | Exibe os arquivos em formato de **lista detalhada**                  |
| -h           | Exibe tamanhos em **formato legível** (KB, MB, GB).                  |
| -r           | Lista os arquivos em **ordem reversa**                               |
| -t           | Ordena pelos **tempos de modificação** mais recentes                 |
| -s           | Ordena pelos **tamanhos dos arquivos**, do maior para o menor.       |
| -r           | Lista **recursivamente** os arquivos dentro de diretórios            |
| -d           | Exibe informações do diretório em vez do seu conteúdo.               |
| -i           | Mostra o número do **inode** de cada arquivo.                        |
| -1           | Mostra um arquivo por linha                                          |
| -F           | para exibir informações sobre o tipo de arquivo.                     |
| --sort=size  | Ordena pelo **tamanho**.                                             |
| --sort=time  | Ordena por **data de modificação**.                                  |
| --time=atime | Exibe o **último acesso** de cada arquivo                            |
| --time=birth | Exibe a **data de criação** (se suportado pelo sistema de arquivos). |
# 1-5 CP
 cp é a abreviação de copy que exemplifica a função basicamente ele copia um arquivo 

#### sintaxe

  ````
  $cp atributos  aquivo-ORIGEM aquivo-DESTINO
````

#### Atributos  comum

| Atributos | Descrição                                             |
| --------- | ----------------------------------------------------- |
| -r        | Copia diretórios recursivamente.                      |
| -i        | Pergunta antes de sobrescrever um arquivo existente   |
| -f        | Força a cópia, sobrescrevendo arquivos sem perguntar. |
| -u        | Copia apenas se o arquivo de origem for mais recente  |
| -n        | Não sobrescreve arquivos existentes                   |
| -p        | Mantém permissões, timestamps e dono do arquivo.      |
| -v        | Modo **verbose**, mostra os arquivos sendo copiado    |
| --backup  | Cria um backup antes de sobrescrever arquivo          |
| --parents | Mantém a estrutura de diretórios da origem            |

# 1-6 MV
mv e um abreviação de mover ele renomear um arquivo mais ele possui outra função também de mover os arquivos 

#### Sintaxe 

````
$mv atributos Origem Destino 
````

- origem : Arquivo ou diretório que será movido ou renomeado.
- Destino: Novo nome ou local para onde o arquivo será movido.

#### Atributos  Comum 


| Atributos | Descrição                                                         |
| --------- | ----------------------------------------------------------------- |
| -i        | **Interativo**, pergunta antes de sobrescrever arquivos.          |
| -f        | **Força** a movimentação sem perguntar                            |
| -n        | **Não sobrescreve** arquivos já existentes no destino.            |
| -v        | **Modo verbose**, exibe os arquivos movidos                       |
| -u        | Move apenas se o arquivo de origem for mais recente que o destino |

# 1-7 Touch
  esse comando cria arquivos  se o arquivo já existir, o `touch` **atualiza** a data de acesso e modificação.

#### Sintaxe
````
$touch atributo NOME_DO_ARQUIVO

````

#### Atributos  Comum


| Atributo                 | Descrição                                         |
| ------------------------ | ------------------------------------------------- |
| -c                       | **Não cria** o arquivo se ele não existir.        |
| -d "DATA"                | Define uma data/hora personalizada.               |
| -t [[CC]YY]MMDDhhmm[.ss] | Define a data e a hora manualmente.               |
| -r ARQUIVO               | Usa a mesma data de modificação de outro arquivo. |

# 1-8  RM

rm e uma abreviação de remover ele faz o que diz remove um arquivo 

````
$rm Atributo ARQUIVO/PASTA
````

#### Atributos  Comum


| Atributos | Descrição                               |
| --------- | --------------------------------------- |
| -i        | Pergunta antes de remover cada arquivo. |
| -f        | **Força** a remoção sem perguntar.      |
| -r ou -R  | Remove **diretórios recursivamente**.   |
| -v        | Mostra os arquivos sendo removidos.     |

# 1-9 ECHO

O comando echo exibe seus argumentos na saída-padrão:

````
$echo atributos texto
````

| Atributos | Descriçao                                             |
| --------- | ----------------------------------------------------- |
| -n        | **Não pula linha** no final da saída.                 |
| -e        | Habilita **sequências de escape** (`\n`, `\t`, etc.). |
| -E        | Desativa interpretações de escape (padrão).           |

----- 
# Referencias 

- [Livro Como o Linux funciona: O que todo superusuário deveria saber](https://www.kufunda.net/publicdocs/Como%20o%20Linux%20Funciona%20O%20que%20todo%20superusu%C3%A1rio%20deveria%20saber%20(Brian%20Ward).pdf)
 