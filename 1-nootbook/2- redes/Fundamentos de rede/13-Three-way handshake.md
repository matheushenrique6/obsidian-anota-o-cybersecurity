2025-01-18 23:11

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1 O que e Three-way handshake
é um mecanismo especificado na documentação do protocolo TCP para o estabelecimento de conexões TCP. 
Ele se comunica usando algumas mensagens especiais:


| Etapa | Mensagem                     | Descrição                                                                                                                                                                                                                                                        |
| ----- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Sincronização(syn)           | Uma mensagem SYN é o pacote inicial enviado por um cliente durante o handshake. Este pacote é usado para iniciar uma conexão e sincronizar os dois dispositivos juntos (explicaremos isso mais adiante).                                                         |
| 2     | Sincronização/Reconhecimento | Este pacote é enviado pelo dispositivo receptor (servidor) para confirmar a tentativa de sincronização do cliente.                                                                                                                                               |
| 3     | ACK                          | O pacote de confirmação pode ser usado pelo cliente ou pelo servidor para confirmar que uma série de mensagens/pacotes foram recebidos com sucesso.                                                                                                              |
| 4     | DADOS                        | Depois que uma conexão é estabelecida, os dados (como bytes de um arquivo) são enviados por meio da mensagem "DATA".                                                                                                                                             |
| 5     | FIM                          | Este pacote é usado para fechar a conexão _de forma limpa (correta)_ após sua conclusão.                                                                                                                                                                         |
| #     | RST                          | Este pacote encerra abruptamente toda a comunicação. Este é o último recurso e indica que houve algum problema durante o processo. Por exemplo, se o serviço ou aplicativo não estiver funcionando corretamente, ou o sistema tiver falhas como recursos baixos. |
O diagrama abaixo mostra um processo normal de Three-way handshake entre Alice e Bob
![[67dc0504ffa42cac0579cfeb64227ccb.svg]]

Qualquer dado enviado recebe uma sequência numérica aleatória e é reconstruído usando essa sequência numérica e incrementando em 1. Ambos os computadores devem concordar com a mesma sequência numérica para que os dados sejam enviados na ordem correta. Essa ordem é acordada durante três etapas:

1. SYN - Cliente: Aqui está meu Número de Sequência Inicial (ISN) para  SYN cronizar com (0)
2. SYN/ACK - Servidor: Aqui está meu Número de Sequência Inicial (ISN) para  sincronizar SYN com (5.000), e eu  reconheço sua sequência numérica inicial (0)
3. ACK - Cliente: Eu  reconheço seu Número de Sequência Inicial (ISN) de (5.000), aqui estão alguns dados que são meu ISN+1 (0 + 1)

| Dispositivo         | **Sequência Numérica Inicial (ISN)** | **Sequência numérica final** |
| ------------------- | :----------------------------------: | :--------------------------: |
| Cliente (Remetente) |                  0                   |            0+1=1             |
| Cliente (Remetente) |                  1                   |            1+1=2             |
| Cliente (Remetente) |                  2                   |            2+1=3             |

## 2 TCP Fechando uma Conexão:
 Primeiro, o TCP fechará uma conexão quando um dispositivo tiver determinado que o outro dispositivo recebeu todos os dados com sucesso.

Como o TCP reserva recursos do sistema em um dispositivo, é uma prática recomendada fechar as conexões TCP o mais rápido possível.

Para iniciar o fechamento de uma conexão TCP , o dispositivo enviará um pacote "FIN" para o outro dispositivo. Claro, com TCP , o outro dispositivo também terá que reconhecer esse pacote.
![[d29463eda80fa9e4cbe78b16aa5d9f87.svg]]

Na ilustração, podemos ver que Alice enviou a Bob um pacote " **FIN** ". Como Bob recebeu isso, ele deixará Alice saber que o recebeu e que também quer fechar a conexão (usando FIN). Alice ouviu Bob alto e claro e deixará Bob saber que ela reconhece isso.

----- 
# Referencias 
https://gitbook.ganeshicmc.com/redes/three-way-handshake