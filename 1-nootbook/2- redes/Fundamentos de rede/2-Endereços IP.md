2025-01-10 21:36

Status: #Em-desenvolvimento 

Tags: [[Redes]] 

---- 
# 1-1 O Que é um IP
um endereço IP (ou endereço **de Protocolo** **de** Internet )pode ser usado como uma forma de identificar um host em uma rede por um período de tempo, onde esse endereço IP pode então ser associado a outro dispositivo sem que o endereço IP seja alterado. Primeiro,
![[a0de0d68641982ddf1a8c5a9f1984c4c.png]]Um endereço **IP**  é um conjunto de números que são divididos em quatro octetos. O valor de cada octeto será resumido como o endereço IP do dispositivo na rede. Esse número é calculado por meio de uma técnica conhecida como endereçamento IP e sub-rede, mas isso é para outro dia. O que é importante entender aqui é que os endereços IP podem mudar de dispositivo para dispositivo, mas não podem estar ativos simultaneamente mais de uma vez dentro da mesma rede
 Endereços IP seguem um conjunto de padrões conhecidos como protocolos. Esses protocolos são a espinha dorsal da rede e forçam muitos dispositivos a se comunicarem na mesma linguagem, o que é algo que abordaremos em outra ocasião. No entanto, devemos lembrar que os dispositivos podem estar em uma rede privada e pública. Dependendo de onde eles estão, determinará que tipo de endereço IP eles têm: um endereço IP público ou privado.

Um endereço público é usado para identificar o dispositivo na Internet, enquanto um endereço privado é usado para identificar um dispositivo entre outros dispositivos. Veja a tabela e a captura de tela abaixo como exemplo. Aqui temos dois dispositivos em uma rede privada:![[Captura de tela 2025-01-09 150113.png]]

Esses dois dispositivos poderão usar seus endereços IP privados para se comunicarem entre si. No entanto, quaisquer dados enviados para a Internet de qualquer um desses dispositivos serão identificados pelo mesmo endereço IP público. Endereços IP públicos são fornecidos pelo seu **I** internet Service **Provider** (ou **ISP** ) por uma taxa mensal (sua conta!)
À medida que mais e mais dispositivos se conectam, fica cada vez mais difícil obter um endereço público que ainda não esteja em uso. Por exemplo, a Cisco, uma gigante da indústria no mundo das redes, estimou que haveria aproximadamente 50 bilhões de dispositivos conectados à Internet até o final de 2021. [(Cisco., 2021)](https://www.cisco.com/c/dam/en_us/about/ac79/docs/innov/IoT_IBSG_0411FINAL.pdf) . Insira as versões de endereço IP. Até agora, discutimos apenas uma versão do esquema de endereçamento do Protocolo de Internet conhecido como IPv4, que usa um sistema de numeração de 2^32 endereços IP (4,29 bilhões) -- então você pode ver por que há tanta escassez!

IPv6 é uma nova iteração do esquema de endereçamento do Protocolo de Internet para ajudar a lidar com esse problema. Embora pareça mais assustador, ele ostenta alguns benefícios:

- Suporta até 2^128 endereços IP (mais de 340 trilhões), resolvendo os problemas enfrentados com IPv4
- Mais eficiente devido às novas metodologias
# 1-2 IPv4
# 1-3 IPv6

## 1-4 Ping (ICMP)
 Ping é uma das ferramentas de rede mais fundamentais disponíveis para nós. Ping usa pacotes ICMP (Internet Control **Message** **Protocol** ) **para** **determinar** **o** desempenho de uma conexão entre dispositivos, por exemplo, se a conexão existe ou é confiável.
O tempo que os pacotes ICMP levam para viajar entre dispositivos é medido por ping, como na captura de tela abaixo. Essa medição é feita usando o pacote de eco do ICMP e, em seguida, a resposta de eco do ICMP do dispositivo de destino.
Pings podem ser realizados em dispositivos em uma rede, como sua rede doméstica ou recursos como sites. Esta ferramenta pode ser facilmente usada e vem instalada em sistemas operacionais (OSs) como Linux e Windows. A sintaxe para fazer um ping simples é `ping IP address or website URL`. Vamos ver isso em ação na captura de tela abaixo.![[Pasted image 20250109153510.png]]
Aqui estamos fazendo ping em um dispositivo que tem o endereço privado _192.168.1.254_ . O ping nos informa que enviamos seis pacotes ICMP, todos recebidos com um tempo médio de 4,16 milissegundos.
Agora você fará a mesma coisa para fazer ping no endereço de " **8.8.8.8** " no site implantável nesta tarefa. Fazer ping no endereço correto revelará um sinalizador para responder à seguinte pergunta abaixo.
Qual sinalizador você recebe quando faz pingem 8.8.8.8?
![[Gravação de Tela 2025-01-09 152601.mp4]]


----- 
# Referencias 
