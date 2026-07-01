2025-01-14 16:25

Status: #concluido 

Tags: [[Redes]] 


---- 
# 1 conceitos Gerais 
A sub-rede é obtida dividindo-se o número de hosts que podem caber na rede, representado por um número chamado máscara de sub-rede. 
Como podemos lembrar, um endereço [[2-Endereços IP#O Que é um IP|IP]] é composto de quatro seções chamadas octetos. O mesmo vale para uma máscara de sub-rede que também é representada como um número de quatro bytes (32 bits), variando de 0 a 255 (0-255).
![[a0de0d68641982ddf1a8c5a9f1984c4c.png]]
As sub-redes usam endereços IP de três maneiras diferentes:

- Identifique o endereço de rede
- Identifique o endereço do host
- Identifique o gateway padrão

| Tipo             | Propósito                                                                                                                                | Explicação                                                                                                                                                                                                                                                                                                | Exemplo       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| Endereço de Rede | Este endereço identifica o início da rede real e é usado para identificar a existência de uma rede.                                      | Por exemplo, um dispositivo com o endereço IP 192.168.1.100 estará na rede identificada por 192.168.1.0                                                                                                                                                                                                   | 192.168.1.0   |
| Endereço do host | Um endereço IP aqui é usado para identificar um dispositivo na sub-rede                                                                  | Por exemplo, um dispositivo terá o endereço de rede 192.168.1.1                                                                                                                                                                                                                                           | 192.168.1.100 |
| Gateway padrão   | O endereço de gateway padrão é um endereço especial atribuído a um dispositivo na rede que é capaz de enviar informações para outra rede | Quaisquer dados que precisem ir para um dispositivo que não esteja na mesma rede (ou seja, não esteja em 192.168.1.0) serão enviados para este dispositivo. Esses dispositivos podem usar qualquer endereço de host, mas geralmente usam o primeiro ou o último endereço de host em uma rede (.1 ou .254) | 192.168.1.254 |


----- 
# Referencias 
