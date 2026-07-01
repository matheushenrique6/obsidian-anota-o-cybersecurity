2025-01-14 21:44

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1-1 O Que ARP
  A nossa impressão digital possui dois endereços o  ([[3-Endereços MAC|MAC]]) que e um endereço físico associado a sua maquina e [[2-Endereços IP|IP]]  que esta associado a sua rede quando o seu computador se desconecta da rede, ele perde o endereço [[2-Endereços IP|IP]] ao restabelecer a conexão ele assume um novo  um novo endereço dentro da rede agora como a rede vai saber diferencia o envio através do [[3-Endereços MAC|MAC]]  que nunca muda o que ARP faz ele permite que um dispositivo  associe seu endereço MAC a um endereço IP na rede. Cada dispositivo em uma rede manterá um log dos endereços MAC associados a outros dispositivos.
    Quando dispositivos desejam se comunicar com outro, eles enviarão uma transmissão para toda a rede procurando pelo dispositivo específico. Dispositivos podem usar ARP para encontrar o endereço MAC (e, portanto, o identificador físico) de um dispositivo para comunicação.
	 O ARP mantém uma lista atualizada de endereços MAC e seus endereços IP associados. Esta lista é normalmente mantida por um gateway ou roteador
  
## 1-2 Como funciona o ARP ?
Cada dispositivo dentro de uma rede tem um memoria para armazenar informações, que é chamado de cache. No contexto do ARP , esse cache armazena os identificadores de outros dispositivos na rede.

Para mapear esses dois identificadores juntos (endereço [[2-Endereços IP|IP]]  e endereço [[3-Endereços MAC|MAC]] ), o ARP envia dois tipos de mensagens:

1. **Solicitação ARP**
2. **Resposta ARP**

Quando uma **solicitação** **ARP** é enviada, uma mensagem é transmitida na rede para outros dispositivos perguntando: "Qual é o endereço Mac que possui esse endereço IP?" Quando os outros dispositivos recebem essa mensagem, eles só responderão se possuírem esse endereço IP e enviarão uma **resposta** **ARP** com seu endereço MAC. O dispositivo solicitante agora pode lembrar desse mapeamento e armazená-lo em seu **cache** **ARP** para uso futuro.
![[Pasted image 20250114220325.png]]

----- 
# Referencias 
 
  - https://www.ibm.com/docs/pt-br/aix/7.3?topic=protocols-address-resolution-protocol