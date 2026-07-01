2025-01-10 21:38

Status: #concluido 

Tags: [[Redes]] 

---- 
# 1-1 conceitos Gerais 
Dispositivos em uma rede terão uma interface de rede física, que é uma placa de microchip encontrada na placa-mãe do dispositivo. Esta interface de rede recebe um endereço exclusivo na fábrica em que foi construída, chamado de endereço **MAC** ( Media Access Control). O endereço MAC é um número hexadecimal **de doze caracteres (** _um sistema de numeração de base dezesseis usado na computação para representar números_ ) dividido em dois e separado por dois pontos. Esses dois pontos são considerados separadores. Por exemplo, _a4:c3:f0:85:ac:2d_ . Os primeiros seis caracteres representam a empresa que fez a interface de rede, e os últimos seis são um número exclusivo.![[Pasted image 20250109150356.png]]
No entanto, uma coisa interessante com endereços MAC é que eles podem ser falsificados ou "falsificados" em um processo conhecido como spoofing. Esse spoofing ocorre quando um dispositivo em rede finge se identificar como outro usando seu endereço MAC. Quando isso ocorre, muitas vezes pode quebrar projetos de segurança mal implementados que assumem que os dispositivos que falam em uma rede são confiáveis. Considere o seguinte cenário: um firewall é configurado para permitir qualquer comunicação indo e vindo do endereço MAC do administrador. Se um dispositivo fingisse ou "falsificasse" esse endereço MAC, o firewall agora pensaria que está recebendo comunicação do administrador quando não está.

Locais como cafés, cafeterias e hotéis geralmente usam o controle de endereço MAC ao usar seu Wi-Fi "Convidado" ou "Público". Essa configuração pode oferecer melhores serviços, ou seja, uma conexão mais rápida por um preço se você estiver disposto a pagar a taxa por dispositivo. O **laboratório interativo anexado a esta tarefa** foi feito para replicar esse cenário!

## 1-2 Prático 
Os laboratórios interativos simulam uma rede Wi-Fi de hotel onde você tem que pagar pelo serviço. Você notará que o roteador não está permitindo os pacotes de Bob (azul) para o site TryHackMe e os está colocando na lixeira, mas os pacotes de Alice (verde) estão passando bem porque ela pagou pelo Wi-Fi. Tente alterar o endereço MAC de Bob para o mesmo de Alice para ver o que acontece.   ![[Gravação de Tela 2025-01-09 152903.mp4]]




----- 
# Referencias 
