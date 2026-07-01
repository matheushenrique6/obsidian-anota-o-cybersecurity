2025-01-20 20:29

Status: #concluido 

Tags: [[Redes]] 

---- 
# 1 Protocolo UDP/IP
 eu um protocolo de transferência de dados como o [[12-Modelo TCP#O Que é TCP|TCP]] mais diferente dele não possui o [[13-Three-way handshake|Three-way handshake]]  nem nenhuma forma de verificação ela apenas envia os dados sendo bem mais rápida que protocolo [[12-Modelo TCP#O Que é TCP|TCP]] mais em contrapartida  pode acometer a perda dos pacote  ele não será reenviado. Como resultado, os aplicativos que utilizam UDP devem ser capazes de tolerar erros, perdas e duplicações.
## 2 Pacotes UDP
  
Pacotes UDP são muito mais simples que pacotes TCP e têm menos cabeçalhos. No entanto, ambos os protocolos compartilham alguns cabeçalhos padrão, que são os que estão anotados na tabela abaixo:


| **Cabeçalho**          | **Descrição**                                                                                                                                                                                                                                                        |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tempo de Viver ( TTL ) | Este campo define um temporizador de expiração para o pacote, para que ele não obstrua sua rede caso nunca consiga alcançar um host ou escapar!                                                                                                                      |
| Endereço de origem     | O endereço IP do dispositivo de onde o pacote está sendo enviado, para que os dados saibam para onde retornar.                                                                                                                                                       |
| Endereço de destino    | O endereço IP do dispositivo para o qual o pacote está sendo enviado, para que os dados saibam para onde viajar em seguida.                                                                                                                                          |
| Porta de origem        | Este valor é a porta que é aberta pelo remetente para enviar o pacote UDP . Este valor é escolhido aleatoriamente (dentre as portas de 0-65535 que ainda não estão em uso no momento).                                                                               |
| Porto de destino       | Este valor é o número da porta em que um aplicativo ou serviço está sendo executado no host remoto (aquele que recebe os dados); por exemplo, um servidor web em execução na porta 80. Diferentemente da porta de origem, esse valor não é escolhido aleatoriamente. |
| Dados                  | Este cabeçalho é onde os dados, ou seja, bytes de um arquivo que está sendo transmitido, são armazenados.                                                                                                                                                            |
O diagrama abaixo mostra uma conexão UDP normal entre Alice e Bob. Na vida real, isso seria entre dois dispositivos.
![[53d459ccda57e5fdea0dafe7e64ffe7c.svg]]


----- 
# Referencias 
- https://www.cloudflare.com/pt-br/learning/ddos/glossary/user-datagram-protocol-udp/