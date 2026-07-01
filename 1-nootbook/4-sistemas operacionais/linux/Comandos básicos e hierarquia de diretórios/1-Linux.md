2025-01-28 15:29

Status: #Em-desenvolvimento 

Tags: [[Sistemas-Operacionais]] | [[Linux]] 

---- 
# O que é Linux 

o que muitas pessoal pensam que o Linux e um sistema operacional  mais na verdade ele e apenas o kernel. o Linux  é divido em  3 camadas  Hardware ,kernel e processos![[Captura de tela 2025-01-29 122922.png]]
## 1-camada Hardware 
Hardware que esta na base do sistema  que e formada por processador memoria ram ssd  placa de vídeo  placa de rede e etc.  esse conjunto realiza o processamento de dados além de ler e escrever 
Toda entrada e saída dos dispositivos periféricos flui pela memória principal, também na forma de um conjunto de bits. Uma CPU é somente algo que executa operações na memória: ela lê instruções e dados da memória e escreve dados de volta nela.

## 2-camada: Kernel 

que é o núcleo do sistema operacional. O kernel é um software que reside na memória e diz à CPU o que ela deve fazer. Ele administra o hardware e atua principalmente como uma interface entre esse e qualquer programa em execução.

Uma das tarefas do kernel consiste em separar a memória em várias subdivisões, e ele deve manter determinadas informações de estado sobre essas subdivisões o tempo todo. Cada processo obtém sua própria quota de memória, e o kernel deve garantir que cada processo atenha-se à sua quota.
O kernel é responsável pelo gerenciamento das tarefas em quatro áreas gerais do sistema:
 
 - Processos – o kernel é responsável por determinar quais processos têm permissão para usar a CPU
 - Memória – o kernel deve ajudar a monitorar toda a memória – que parte está alocada no momento para um processo em particular, que parte deve ser compartilhada entre os processos e que parte está livre
 - Device drivers – o kernel atua como uma interface entre o hardware (por exemplo, um disco) e os processos. Normalmente, operar o hardware é uma tarefa do kernel
 - Chamadas de sistema e suporte – os processos normalmente usam chamadas de sistema para se comunicar com o kernel.

## 3-1 camada: processos 

programas em execução administrados pelo kernel – formam coletivamente o nível mais alto do sistema, chamado de espaço de usuário   
 qualquer sistema operacional  moderno executa vários processos simulamento se eu te dizer que não e bem assim que funciona na verdade o processador executa um processo por vez  cada processo utiliza a CPU durante uma pequena fração de segundo e depois faz uma pausa;
 cada processo utiliza a CPU durante uma pequena fração de segundo e depois faz uma pausa;
 Cada porção de tempo – chamada de time slice (fatia de tempo) – dá a um processo tempo suficiente para efetuar um processamento 
## 3-2 Gerenciamento de memória

 O kernel deve  administra a memoria  ele possui algum requisitos que deve ser cumpridos para funcionamento correto da maquina  
  - O kernel deve ter sua própria área privada na memória, à qual os processos de usuário não deverão ter acesso.
  - Cada processo de usuário deve ter sua própria seção de memória.
  - Um processo de usuário não poderá ter acesso à memória privada de outro processo.
  - Os processos de usuário podem compartilhar memória. 
  - Partes da memória dos processos de usuário podem ser somente para leitura
  - O sistema pode usar mais memória do que está fisicamente presente ao usar o espaço em disco como auxiliar.
As CPUs modernas incluem uma MMU (Memory Management Unit, ou Unidade de gerenciamento de memória) que permite ter um esquema de acesso à memória chamado memória virtual. Ao usar a memória virtual, um processo não acessa diretamente a memória por meio de sua localização física no hardware. Em vez disso, o kernel configura cada processo para que atue como se ele tivesse todo o computador para si mesmo. Quando o processo acessa alguma parte de sua memória, a MMU intercepta o acesso e utiliza um mapeamento de endereços de memória para traduzir o endereço de memória do processo para um endereço realmente físico na memória do computador.

## 3-2 Device drivers e gerenciamento de dispositivos

A função do kernel em relação aos dispositivos é bem simples. Um dispositivo normalmente é acessível somente em modo kernel, pois acessos impróprios (por exemplo, um processo de usuário que solicite um desligamento de energia) poderiam provocar falhas no computador. Outro problema é que dispositivos diferentes raramente têm a mesma interface de programação, mesmo que os dispositivos realizem a mesma tarefa, por exemplo, duas placas de rede diferentes. Sendo assim, os device drivers, tradicionalmente, têm feito parte do kernel e se esforçam em apresentar uma interface uniforme aos processos de usuário para simplificar o trabalho dos desenvolvedores de software.

## 3-3 Chamadas de sistema e suporte

executam tarefas específicas que um processo de usuário sozinho não poderá efetuar ações como ler ou escrever  duas chamada de sitemas que podem ser  utilizada nessa tarefa  sao 
 - fork() – quando um processo chama fork(), o kernel cria uma cópia praticamente idêntica do processo
 - exec() – quando um processo chama exec(programa), o kernel inicia programa, substituindo o processo corrente.

![[Captura de tela 2025-01-30 154505.png]]

## 3-4 Espaço de usuário

o espaço de usuário e dividido em dois níveis o nível superior e o nível inferior![[Captura de tela 2025-02-03 140345.png]]  

 nos níveis superior e executado a interface do usuários e navegador web e alguns aplicativos 
 nos níveis inferior temos a configuração de rede, bus de comunicação ,logging de diagnósticos e algumas outras funções que  estão  na camada de usuário

## 3-5 Usuários

Um usuário é uma entidade que pode executar processos e ser dono de arquivos. Um usuário está associado a um nome de usuário. Por exemplo, um sistema pode ter um usuário chamado billyjoe. No entanto o kernel não administra os nomes de usuário; em vez disso, ele identifica os usuários por meio de identificadores numéricos simples chamados de userids.

## 4-1 Historia do Linux 
  
 
----- 
# Referencias

 - [Livro Como o Linux funciona: O que todo superusuário deveria saber](https://www.kufunda.net/publicdocs/Como%20o%20Linux%20Funciona%20O%20que%20todo%20superusu%C3%A1rio%20deveria%20saber%20(Brian%20Ward).pdf)
