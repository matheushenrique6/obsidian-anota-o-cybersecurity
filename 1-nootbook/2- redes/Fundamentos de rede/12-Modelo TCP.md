2025-01-18 20:53

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1-1 O Que é TCP
Transmission  Control  protocol, muito similar ao[[10-Modelo OSI|Modelo OSI]] mais diferente dele possui apenas quatro camadas 
Essas camadas são:

##  2-1 Interface de rede
ela equivale a camada  [[10-Modelo OSI#Physical|Physical]] e a [[10-Modelo OSI#Data Link|## Data Link]]
refere a parte física da rede cabos,[[5-Switch|Switch]],[[4-Roteador|Roteador]], e etc.
aqui também acontece a  conexão entre dois nós conectados fisicamente em uma rede.
é composta por duas partes: o controle de enlace lógico (LLC), que identifica e checa erros; e o media access control ([[3-Endereços MAC|MAC]]), que usa endereços MAC para conectar e definir permissões nos dispositivos. É responsável por controlar o fluxo (recepção, delimitação e transmissão de quadros) e também estabelece um protocolo de comunicação entre sistemas diretamente conectados.


## 2-2 Internet
ela equivale a camada  [[10-Modelo OSI#Network|Network]]
**controla o fluxo e o roteamento do tráfego** para garantir que os dados sejam enviados com rapidez e precisão. Essa camada também é responsável por remontar o pacote de dados no destino. Se houver muito tráfego de Internet, a camada de Internet pode demorar um pouco mais para enviar um arquivo, mas reduzirá a chance de um erro corromper esse arquivo
## 2-3 Transporte
ela equivale a camada  [[10-Modelo OSI#Transport|Transport]]
 **oferece uma conexão de dados confiável** entre dois dispositivos de comunicação. e  divide os dados em pacotes, reconhece os pacotes que recebeu do remetente e garante que o destinatário reconheça os pacotes que receber.
## 2-4 Aplicativo
ela equivale a camada  [[10-Modelo OSI#Session|Session]], [[10-Modelo OSI#presentation|presentation]] e a [[10-Modelo OSI#application|application]]
Esta camada é responsável por estabelecer e encerrar a conexão entre hosts. É ela quem inicia e sincroniza os hosts. Além de realizar o estabelecimento das sessões, esta camada também provém algum suporte a elas, como registros de log e realização de tarefas de segurança. também 
converte o formato do dado recebido pela camada de Aplicação em um formato comum a ser usado na transmissão desse dado, ou seja, um formato entendido pelo protocolo usado
programas que garantem a interação humano máquina (máquina destinatária e o usuário da aplicação).  
Oferece protocolos que permitem que um software envie e receba informações significativas para os usuários. Por isso, é altamente usada por itens como navegador de internet e cliente de e-mail. Alguns protocolos utilizados nesta camada são: HTTP, SMTP, FTP, Telnet, SIP, RDP, IRC, SNMP, NNTP,POP3, IMAP, BitTorrent, DNS, ICMP.

## 2-5 Pacotes TCP 
contêm várias seções de informações conhecidas como cabeçalhos que são adicionados do encapsulamento. Vamos explicar alguns dos cabeçalhos cruciais na tabela abaixo:



|        Cabeçalho         | Descrição                                                                                                                                                                                                                                                            |
| :----------------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     Porta de origem      | Este valor é a porta aberta pelo remetente para enviar o pacote TCP . Este valor é escolhido aleatoriamente (dentre as portas de 0-65535 que ainda não estão em uso no momento).                                                                                     |
|     Porto de destino     | Este valor é o número da porta em que um aplicativo ou serviço está sendo executado no host remoto (aquele que recebe os dados); por exemplo, um servidor web em execução na porta 80. Diferentemente da porta de origem, esse valor não é escolhido aleatoriamente. |
|       IP de origem       | Este é o endereço IP do dispositivo que está enviando o pacote.                                                                                                                                                                                                      |
|      IP de destino       | Este é o endereço IP do dispositivo para o qual o pacote é destinado.                                                                                                                                                                                                |
|   Número de sequência    | Quando ocorre uma conexão, o primeiro pedaço de dados transmitido recebe um número aleatório. Explicaremos isso mais a fundo mais adiante.                                                                                                                           |
| Número de reconhecimento | depois que um dado recebe um número de sequência, o número do próximo dado terá o número de sequência + 1. Também explicaremos isso mais detalhadamente mais adiante.                                                                                                |
|   Soma de verificação    | Este valor é o que dá integridade ao TCP . Um cálculo matemático é feito onde a saída é lembrada. Quando o dispositivo receptor realiza o cálculo matemático, os dados devem estar corrompidos se a saída for diferente do que foi enviado.                          |
|          Dados           | Este cabeçalho é onde os dados, ou seja, bytes de um arquivo que está sendo transmitido, são armazenados.                                                                                                                                                            |
|          Dados           | Este cabeçalho determina como o pacote deve ser manipulado por cada dispositivo durante o processo de handshake. Flags específicos determinarão comportamentos específicos, que é o que explicaremos abaixo.                                                         |

----- 
# Referencias 
https://pt.wikipedia.org/wiki/TCP/IP
https://www.avg.com/pt/signal/what-is-tcp-ip