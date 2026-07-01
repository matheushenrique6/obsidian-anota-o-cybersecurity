2025-01-17 15:28

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1-1 O que são pacotes de rede 

pacotes de rede é uma fração de dados transmitidos pela camada de [[10-Modelo OSI#Network |Network]]  que contem cabeçalho e quadros.  
 
## 2-1 Cabeçalho
cabeçalho contém informações de controle e metadados necessários para que o pacote seja transmitido e processado corretamente ao longo da rede.
a estrutura dele varia dependendo do protocolo  TCP/IP UDP.


###  2-2 Cabeçalho UDP
  
  - **Porta de Origem (16 bits)**:
    
    - Indica a porta do remetente. Este campo é opcional e pode ser 0 se a aplicação não precisar especificar uma porta de origem.
- **Porta de Destino (16 bits)**:
    
    - Especifica a porta do destinatário, que geralmente está associada a um serviço ou aplicação.
- **Comprimento (16 bits)**:
    
    - Representa o tamanho total do datagrama UDP, incluindo o cabeçalho e os dados (payload).
    - Valor mínimo: 8 bytes (apenas o cabeçalho).
- **Checksum (16 bits)**:
    
    - Usado para verificar a integridade dos dados e do cabeçalho. Se o checksum não corresponder ao valor esperado no destinatário, o datagrama pode ser descartado.
    - Esse campo é opcional no IPv4, mas obrigatório no IPv6.
  
# 2-3 Quadro 
 são pequenos pedaços de dados que, quando se formam juntos, formam uma informação ou mensagem maior. são formados na camada de link de dados, o que significa que não há informações como endereços IP. então são encasaladas em pacote 

----- 
# Referencias 
 
 - https://www.baeldung.com/cs/osi-packets-vs-frames
 