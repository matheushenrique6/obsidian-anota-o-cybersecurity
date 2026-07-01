2025-01-15 15:50

Status: #concluido 

Tags: [[Redes]] 

---- 
#  1-1 **Open** Systems **Interconnection** Model


 o modelo Osi um forma conceitual usado para entender  e descrever as funcionalidades e interações entre os diferentes protocolos de rede. Ele 
 funciona através de padronização de protocolos de rede foi    desenvolvido pela International Organization for Standardization (ISO) no final da década de 1970 que classifica protocolos em grupos específicos, ou camadas.
![[6d17472b87f8792dadde3bb06aa1fdaa.svg]]

----
## 2-1 Physical
 essa e a primeira camada do modelo Osi como o próprio nome já diz ela se refere a parte física da rede cabos,[[5-Switch|Switch]],[[4-Roteador|Roteador]], e etc. 
![[55aa4167dbe16129b84867993bce223d.svg]]

----
## 2-2 Data Link
  É nesta parte que ocorre a conexão entre dois nós conectados fisicamente em uma rede. Essa camada do modelo OSI é composta por duas partes: o controle de enlace lógico (LLC), que identifica e checa erros; e o media access control ([[3-Endereços MAC|MAC]]), que usa endereços MAC para conectar e definir permissões nos dispositivos. É responsável por controlar o fluxo (recepção, delimitação e transmissão de quadros) e também estabelece um protocolo de comunicação entre sistemas diretamente conectados.

----

## 2-3 Network
 lida com o roteamento e envio de dados entre redes diferentes. Os protocolos mais importantes nesta camada são IP e ICMP. 
 Enquanto alguns protocolos nesta camada determinam exatamente qual é o caminho "ótimo" que os dados devem tomar para chegar a um dispositivo, só devemos saber sobre sua existência neste estágio do módulo de rede. Resumidamente, esses protocolos incluem OSPF (Open Shortest Path First) e RIP (Routing **Information** Protocol **)** . **Os** fatores que **decidem** qual **rota** é **tomada** **são** decididos **pelo** seguinte **:**
![[893620a3545775f0fbbd75ea4bc4a946.svg]]
- Qual caminho é o mais curto? Ou seja, tem a menor quantidade de dispositivos que o pacote precisa atravessar.
- Qual caminho é o mais confiável? Ou seja, pacotes já foram perdidos nesse caminho antes?
- Qual caminho tem a conexão física mais rápida? Ou seja, um caminho está usando uma conexão de cobre (mais lenta) ou uma fibra (consideravelmente mais rápida)?

----
## 2-4 Transport

ela é  é responsável por receber os dados enviados pela camada de sessão e segmentá-los para que sejam enviados a camada de rede, que por sua vez, transforma esses segmentos em pacotes.  
Protocolos muito comuns dessa camada são os protocolos TCP em UDP.

#### 2-4.1 TCP
 é usado para situações como compartilhamento de arquivos, navegação na internet ou envio de e-mail. Esse uso é porque esses serviços exigem que os dados sejam precisos e completos (não adianta ter meio arquivo!).

| **Vantagens do TCP**                                                                        | **Desvantagens do TCP**                                                                                                                                  |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Garante a precisão dos dados.                                                               | Requer uma conexão confiável entre os dois dispositivos. Se um pequeno pedaço de dados não for recebido, o pedaço inteiro de dados não poderá ser usado. |
| Capaz de sincronizar dois dispositivos para evitar que um ao outro seja inundado com dados. | Uma conexão lenta pode causar gargalos em outro dispositivo, pois a conexão ficará reservada no computador receptor o tempo todo.                        |
| Executa muito mais processos para maior confiabilidade.                                     | O TCP é significativamente mais lento que o UDP porque mais trabalho precisa ser feito pelos dispositivos que usam esse protocolo.                       |


 podemos ver como a imagem de um gato é dividida em pequenos pedaços de dados (conhecidos como pacotes) do "servidor web", onde o "computador" reconstrói a imagem do gato na ordem correta.
![[d47215ad75f503af0b06dacca9ebace6.svg]]

#### 2-4.2 UDP
 Este protocolo não é nem de longe tão avançado quanto seu irmão - o protocolo TCP . Ele não ostenta os muitos recursos oferecidos pelo **TCP** , como verificação de erros e confiabilidade. Na verdade, qualquer dado que é enviado via **UDP** é enviado para o computador, quer chegue lá ou não. Não há sincronização entre os dois dispositivos ou garantia; apenas torça pelo melhor e cruze os dedos.
 ![[Captura de tela 2025-01-16 160506.png]]
Usando o mesmo exemplo anterior, agora podemos ver que apenas os Pacotes #1 e #3 foram recebidos pelo "Computador", o que significa que metade da imagem está faltando.
![[3259184a7fd3dafed265974c31fc8c46.svg]]

----
## 2-5 Session

Esta camada é responsável por estabelecer e encerrar a conexão entre hosts. É ela quem inicia e sincroniza os hosts. Além de realizar o estabelecimento das sessões, esta camada também provém algum suporte a elas, como registros de log e realização de tarefas de segurança.

----
## 2-6 presentation
 converte o formato do dado recebido pela camada de Aplicação em um formato comum a ser usado na transmissão desse dado, ou seja, um formato entendido pelo protocolo usado
 
----
## 2-7 application

 A última camada do modelo OSI é a camada para consumir os dados. Nesta camada, temos os programas que garantem a interação humano-máquina (máquina destinatária e o usuário da aplicação).  
Oferece protocolos que permitem que um software envie e receba informações significativas para os usuários. Por isso, é altamente usada por itens como navegador de internet e cliente de e-mail. Alguns protocolos utilizados nesta camada são: HTTP, SMTP, FTP, Telnet, SIP, RDP, IRC, SNMP, NNTP,POP3, IMAP, BitTorrent, DNS, ICMP.
 



----- 
# Referencias 

 - https://www.alura.com.br/artigos/conhecendo-o-modelo-osi?srsltid=AfmBOopPMLqv7EcBR4WrzAppfrxn1WLGEdvlb-unbKrMm5b21uBhzvD4
 
- https://community.cisco.com/t5/artigos-gerais/modelo-osi-e-suas-camadas/ta-p/5052369