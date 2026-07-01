2025-01-21 21:15

Status: #concluido 

Tags:[[Redes]] 

---- 
# 1 O que Firewall

um sistema de segurança que funciona como uma barreira ou gateways que monitora e controla o trafico da rede.  ele cria pontos de obstrução para afunilar o trafego e analisa de acordo com um conjunto de parâmetros programados e medidas adequadas. Alguns firewalls também rastreiam o tráfego e as conexões em registros de auditoria para referenciar o que foi permitido ou bloqueado
![[what-is-a-firewall.svg]]
## 2-1 Tipos de Firewall
Os tipos de firewall podem ser classificados com base na tecnologia usada para filtrar o tráfego e no nível em que eles operam no [[10-Modelo OSI|Modelo OSI]]

### 2-2  **Firewall de Filtragem de Pacotes (Packet Filtering Firewall)**
- **Descrição:** Analisa pacotes de dados individualmente, baseando-se em regras predefinidas, como endereço IP de origem/destino, porta e protocolo.
- **Vantagens:** Simples e eficiente para tráfego básico.
- **Desvantagens:** Não examina o conteúdo dos pacotes e pode ser vulnerável a ataques mais sofisticados.
- **Camada OSI:** Camada de Rede (3) e Transporte (4).
### 2-3  **Firewall de Inspeção de Estado (Stateful Inspection Firewall)**

- **Descrição:** Monitora o estado das conexões ativas e decide o que permitir ou bloquear com base no contexto (estado da conexão).
- **Vantagens:** Mais seguro que o de filtragem simples, pois entende o tráfego como parte de uma conexão.
- **Desvantagens:** Maior consumo de recursos em comparação ao firewall de filtragem de pacotes.
- **Camada OSI:** Camada de Rede (3) e Transporte (4).

### 2-4  **Firewall Proxy (Application Layer Firewall)**
- **Descrição:** Atua como um intermediário, recebendo e analisando solicitações antes de retransmiti-las.
- **Vantagens:** Oferece controle granular sobre aplicativos e maior proteção contra ameaças baseadas em aplicativos.
- **Desvantagens:** Pode ser mais lento, pois exige processamento adicional.
- **Camada OSI:** Camada de Aplicação (7).
### 2-5 **Firewall de Próxima Geração (Next-Generation Firewall - NGFW)**
- **Descrição:** Combina várias tecnologias, como inspeção de estado, prevenção contra intrusões (IPS) e controle granular de aplicativos.
- **Vantagens:** Proteção robusta contra ameaças modernas e recursos avançados, como inspeção de tráfego criptografado.
- **Desvantagens:** Custo mais elevado e maior complexidade.
- **Camada OSI:** Camadas 3 a 7.
### 2-6 **Firewall baseado em Proxy de Circuito**
- **Descrição:** Cria uma conexão intermediária entre o cliente e o servidor, mascarando a identidade de ambos.
- **Vantagens:** Reduz o risco de ataques diretos aos dispositivos conectados.
- **Desvantagens:** Não analisa o conteúdo do tráfego em profundidade.
- **Camada OSI:** Camada de Sessão (5).
### 2-7 **Firewall Virtual**
- **Descrição:** Implementado em ambientes de virtualização e computação em nuvem.
- **Vantagens:** Flexibilidade e integração em arquiteturas de nuvem.
- **Desvantagens:** Pode exigir configurações especializadas.
- **Camada OSI:** Depende do tipo de implementação.
### 2-8 **Firewall em Nuvem (Cloud Firewall)**
- **Descrição:** Implementado como serviço baseado na nuvem (Firewall-as-a-Service, ou FWaaS).
- **Vantagens:** Escalabilidade, fácil gerenciamento e integração com infraestruturas híbridas.
- **Desvantagens:** Dependência de um provedor de serviços e possíveis limitações de personalização.


----- 
# Referencias 

  - https://www.kaspersky.com.br/resource-center/definitions/firewall

  - https://www.cloudflare.com/pt-br/learning/security/what-is-a-firewall/