2025-01-14 22:12

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1-1 O DHCP (Dynamics Host Configuration Protocol) 
  
   a sua função e atribuir um endereço [[2-Endereços IP|IP]] a qualquer dispositivo que se conecte a rede. como isso funciona
   Quando um **dispositivo** se conecta a uma rede, se ele ainda não tiver recebido um endereço [[2-Endereços IP|IP]] manualmente, ele envia uma solicitação ( **DHCP** Discover ) para ver se há algum servidor DHCP na rede. O servidor DHCP então responde com um endereço [[2-Endereços IP|IP]] que o dispositivo poderia usar ( DHCP Offer). O dispositivo então envia uma resposta confirmando que deseja o endereço IP oferecido ( DHCP Request) e, por último, o servidor DHCP envia uma resposta reconhecendo que isso foi concluído, e o dispositivo pode começar a usar o endereço [[2-Endereços IP|IP]]( DHCP ACK).
![[Pasted image 20250114221958.png]]


----- 
# Referencias 
 - https://anlix.io/conexao-pppoe-ou-dhcp-onde-usar-cada-uma/#:~:text=DHCP%20significa%20%E2%80%9CDynamic%20Host%20Configuration,uma%20quantidade%20enorme%20de%20pessoas.